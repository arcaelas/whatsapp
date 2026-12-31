# Media

Envía y recibe imágenes, videos (incluidos clips tipo GIF), audio (incluyendo notas de voz),
stickers, documentos y ubicaciones, y reenvía medios existentes entre chats.

Todos los medios se envían como un `Buffer` — la librería no lee desde disco por ti, por lo que
tú controlas cómo llegan los bytes (filesystem, HTTP, S3, pipe FFmpeg, etc.).

!!! info "Límites de tamaño"
    WhatsApp aplica topes duros sobre los payloads de medios:

    - **Imágenes** ~5 MB
    - **Videos** ~16 MB
    - **Audio / notas de voz** ~16 MB
    - **Documentos** ~100 MB

    Cualquier cosa más grande es rechazada por el servidor antes de la entrega. Comprime o transcodifica
    antes de enviar.

!!! info "Enviables vs. recibibles"
    Puedes enviar `text`, `image`, `video`, `audio`, `sticker`, `document`, `location`, `poll`,
    `vcard` y `event`. Las tarjetas de producto (`product`) solo se reciben, y las invitaciones a
    grupos (`invite`) solo salen con `chat.invite(...who)`.

---

## Configuración

Cada fragmento de abajo asume el mismo cliente. Instáncialo una vez y reutilízalo:

```typescript title="client.ts"
import { WhatsApp, FileSystemEngine } from '@arcaelas/whatsapp';

export const wa = new WhatsApp({
    engine: new FileSystemEngine('.session'),
    phone: 14155551234,
});

await wa.connect((auth) => {
    if (typeof auth === 'string') {
        console.log('Código de emparejamiento:', auth);
    }
});
```

---

## Imágenes

Envía una imagen con un pie opcional. El primer argumento es el identificador destino, el
segundo es el buffer binario.

```typescript title="send-image.ts"
import { readFile } from 'node:fs/promises';
import { wa } from './client';

const buffer = await readFile('./assets/sunset.jpg');

await wa.Message.image('14155557777', buffer, {
    caption: 'Atardecer desde la oficina hoy',
});
```

Detecta las imágenes entrantes con `instanceof wa.Message.Image` y luego llama a `content()` para
obtener los bytes:

```typescript title="receive-image.ts"
import { writeFile } from 'node:fs/promises';
import { join } from 'node:path';
import { wa } from './client';

wa.on('message:created', async (msg, chat) => {
    if (msg instanceof wa.Message.Image) {
        const bytes = await msg.content();
        await writeFile(join('./inbox', `${msg.id}.jpg`), bytes);
        console.log(`Guardados ${bytes.length} bytes de ${chat.name()}`);
        console.log(`${msg.width}x${msg.height}, ${msg.size} bytes anunciados`);

        const thumb = msg.thumb;             // vista previa JPEG embebida, o null
        if (thumb) {
            await writeFile(join('./inbox', `${msg.id}.thumb.jpg`), thumb);
        }
    }
});
```

---

## Videos

La misma forma que las imágenes. Proporciona un buffer MP4; el servidor se encarga de generar la
miniatura.

```typescript title="send-video.ts"
import { readFile } from 'node:fs/promises';
import { wa } from './client';

const clip = await readFile('./assets/demo.mp4');

await wa.Message.video('14155557777', clip, {
    caption: 'Demo rápida del nuevo flujo',
});

// Un clip tipo GIF: WhatsApp lo reproduce en bucle y sin sonido.
await wa.Message.video('14155557777', clip, { gif: true });
```

```typescript title="receive-video.ts"
import { createWriteStream } from 'node:fs';
import { wa } from './client';

wa.on('message:created', async (msg) => {
    if (msg instanceof wa.Message.Video) {
        console.log(`${msg.duration}s, ${msg.width}x${msg.height}`);
        // Canaliza directo a disco — útil para clips grandes.
        const out = createWriteStream(`./inbox/${msg.id}.mp4`);
        (await msg.stream()).pipe(out);
    }
});
```

---

## Audio y notas de voz

El audio se envía por defecto como **push-to-talk** (nota de voz). Pasa `ptt: false` para un archivo
de audio normal.

```typescript title="send-voice-note.ts"
import { readFile } from 'node:fs/promises';
import { wa } from './client';

const ogg = await readFile('./assets/reply.ogg');

// Nota de voz (por defecto)
await wa.Message.audio('14155557777', ogg, { ptt: true });

// Archivo de audio normal
await wa.Message.audio('14155557777', ogg, { ptt: false });
```

El audio entrante expone `ptt`, `duration` y el `waveform` del protocolo:

```typescript title="receive-audio.ts"
import { writeFile } from 'node:fs/promises';
import { wa } from './client';

wa.on('message:created', async (msg) => {
    if (msg instanceof wa.Message.Audio) {
        const kind = msg.ptt ? 'voice-note' : 'audio';
        const bytes = await msg.content();
        await writeFile(`./inbox/${msg.id}-${kind}.ogg`, bytes);
        console.log(`Recibido ${kind}: ${msg.duration}s, ${msg.waveform.length} puntos de onda`);
    }
});
```

---

## Documentos

`file_name` es obligatorio; `mimetype` cae por defecto en `application/octet-stream`.

```typescript title="send-document.ts"
import { readFile } from 'node:fs/promises';
import { wa } from './client';

await wa.Message.document('14155557777', await readFile('./contract.pdf'), {
    file_name: 'contrato.pdf',
    mimetype: 'application/pdf',
    caption: 'Por favor firma la página 4',
});
```

```typescript title="receive-document.ts"
import { writeFile } from 'node:fs/promises';
import { wa } from './client';

wa.on('message:created', async (msg) => {
    if (msg instanceof wa.Message.Document) {
        console.log(msg.name, msg.pages, 'páginas,', msg.size, 'bytes,', msg.mime);
        await writeFile(`./inbox/${msg.name || msg.id}`, await msg.content());
    }
});
```

---

## Stickers

Envía un WebP — estático o animado — y recíbelos con dimensiones y una bandera `animated`:

```typescript title="send-sticker.ts"
import { readFile } from 'node:fs/promises';
import { wa } from './client';

await wa.Message.image('14155557777', await readFile('./assets/party.webp', { sticker: true }));
```

```typescript title="receive-sticker.ts"
import { writeFile } from 'node:fs/promises';
import { wa } from './client';

wa.on('message:created', async (msg) => {
    if (msg instanceof wa.Message.Sticker) {
        console.log(`${msg.width}x${msg.height}`, msg.animated ? '(animado)' : '(estático)');
        await writeFile(`./inbox/${msg.id}.webp`, await msg.content());
    }
});
```

---

## Ubicación

El envío admite un pin estático, con el nombre y la dirección del lugar si se dan; la recepción cubre tanto las ubicaciones estáticas como las en vivo
a través de la subclase `Location`.

```typescript title="send-location.ts"
import { wa } from './client';

await wa.Message.location('14155557777', {
    lat: 40.4168,
    lng: -3.7038,
    name: 'Puerta del Sol',
    address: 'Plaza de la Puerta del Sol, Madrid',
});
```

```typescript title="receive-location.ts"
import { wa } from './client';

wa.on('message:created', (msg) => {
    if (msg instanceof wa.Message.Location) {
        console.log(`Pin: ${msg.lat}, ${msg.lng} ${msg.name ?? ''} ${msg.address ?? ''}`);
        console.log(`URL de Maps: ${msg.link}`);
        if (msg.live) {
            console.log('Ubicación en vivo compartida');
        }
    }
});
```

!!! warning "La ubicación en vivo es solo de recepción"
    La API de envío acepta `{ lat, lng, name?, address? }`: transmitir tu propia ubicación en vivo no está
    soportado. Las ubicaciones en vivo entrantes llegan con `live === true` y las coordenadas de ese
    mensaje; sus actualizaciones de posición posteriores no emiten `message:updated`.

---

## Reenvío

Cualquier instancia de mensaje puede reenviarse a otro chat en una sola llamada. Acepta un
identificador string, un `Chat` o un `Contact`.

```typescript title="forward.ts"
import { wa } from './client';

const ARCHIVE_CID = '14155550000';

wa.on('message:created', async (msg) => {
    // Archiva cada foto que recibo en un chat personal conmigo mismo.
    if (msg instanceof wa.Message.Image && !msg.me) {
        const ok = await msg.forward(ARCHIVE_CID);
        console.log(ok ? 'Reenviado' : 'Falló el reenvío');
    }
});
```

---

## Dónde viven los bytes

La primera vez que llega un mensaje de media (imagen, video, audio, documento o sticker), su binario
se descarga y se guarda junto al timeline del mensaje, en `/chat/<cid>/message/<mid>/content`; el
contenido de un texto, una ubicación, una encuesta, una tarjeta, un evento o un producto se deriva
del mensaje y no se guarda. A partir de ahí, `content()` y `stream()` leen esa copia y solo caen en
una descarga cuando falta, pidiendo a WhatsApp que reenvíe el media que ya caducó. Por eso los
medios viejos se siguen pudiendo leer, y por eso `content()` devuelve un buffer vacío cuando ninguna
de las dos fuentes lo tiene.
