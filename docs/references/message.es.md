# Message

`Message` es la clase raíz para cada mensaje entrante o saliente de WhatsApp. Posee toda la API de
instancia — getters, resolución de autor/chat, contenido, reacciones, respuestas, forwarding,
edición, eliminación —, hereda los envíos de `Sender`, y doce subclases especializadas añaden lo propio de cada payload:

| Subclase | Añade |
| -------- | ----- |
| `Text` | `preview` — la tarjeta del enlace embebido. |
| `Image` | `width`, `height`, `size`, `thumb` |
| `Video` | `width`, `height`, `duration`, `size`, `thumb`, `ptv` |
| `Audio` | `ptt`, `duration`, `size`, `waveform`, `played()` |
| `Sticker` | `width`, `height`, `animated`, `size`, `thumb`, `pack()` |
| `Document` | `name`, `pages`, `size`, `thumb` |
| `Location` | `lat`, `lng`, `name`, `address`, `live`, `link` |
| `Poll` | `multiple`, `options`, `votes()`, `select()` |
| `VCard` | `contacts` — `{ name, phone, email }`, con el teléfono en E.164 (sólo dígitos cuando la tarjeta no trae código de país) y el primer EMAIL, o `null`. |
| `Event` | `name`, `start`, `end`, `canceled`, `link`, `place`, `going`, `attendees()`, `select()` |
| `Product` | `pid`, `name`, `price`, `currency`, `link`, `thumb()`, `photo()`, `sku`, `hidden`, `catalog()` |
| `Invite` | `group`, `name`, `code`, `expires_at` — la invitación a un grupo; `expires_at` es el de la invitación, no el del mensaje temporal. |

`width` y `height` valen `0` cuando el media no los trae, como pasa con una imagen enviada desde
esta sesión cuando baileys no tiene librería de imágenes (`sharp` o `jimp`). Una videonota redonda
llega como `Video` con `ptv: true`; un GIF es un `Video` con `ptv: false`. `thumb` es el JPEG
embebido —PNG en un sticker—, o `null`.

`new wa.Message(timeline)` evalúa el tipo y devuelve la instancia de la subclase correcta. El
timeline es el documento que el engine guarda en `/chat/<cid>/message/<mid>`: los raws exactamente
como los emitió baileys, en orden de llegada y sin sobre. El primero es el `WAMessage` tal como lo
entregó WhatsApp; los siguientes son lo que baileys emitió para él: los mensajes que lo refieren
(reacciones, fijaciones, ediciones, retiros, votos y respuestas de evento, cifrados y además
descifrados al llegar), cada `messages.update` con contenido y el mapeo `{ lid, pn }` cuando el chat
se tradujo de LID a teléfono. Los acuses y los cambios de estado no se suman: dejan un único registro
de entrega con el estado más alto. Cada getter busca en el timeline, de atrás hacia adelante, el
último raw que define su valor, y nada se reescribe: tras una edición, el texto anterior sigue en el
timeline.

---

## Importación

```typescript title="imports.ts"
import {
    WhatsApp,
    message,
    type Message,
    type Text, type Image, type Video, type Audio, type Sticker, type Document,
    type Location, type Poll, type VCard, type Event, type Product, type Invite,
} from '@arcaelas/whatsapp';
```

Los nombres importados con `type` son **tipos**: anotan el código y no existen en runtime. Las
clases viven en la sesión que abre `connect()`: `wa.Message` y sus subclases `wa.Message.Text`,
`wa.Message.Poll`, `wa.Message.Image`, …, que son contra las que se comprueba `instanceof`.
`Product` es la unión del producto del catálogo y de la tarjeta que llega a un chat, e
`instanceof wa.Product` reconoce ambos. `message(init)` es la factory con la que el cliente
construye `wa.Message`.

!!! warning "`instanceof` se comprueba contra `wa.Message.*`"
    `Event` también es un global de Node, y con el `lib` DOM también lo son `Text`, `Image` y
    `Document`: `msg instanceof Event` compila, pero comprueba el global en lugar de la clase de la
    librería. Escribe `msg instanceof wa.Message.Event`.

---

## Detección de tipo en runtime

```typescript title="instanceof.ts" hl_lines="2 6 11 15 19 23"
wa.on('message:created', async (msg, chat) => {
    if (msg instanceof wa.Message.Text) {
        console.log('text:', msg.caption());
        console.log('link card:', msg.preview);
    }
    if (msg instanceof wa.Message.Image) {
        const bytes = await msg.content();
        console.log('image:', msg.width, 'x', msg.height, bytes.length, 'bytes');
    }
    if (msg instanceof wa.Message.Video) {
        const stream = await msg.stream();   // canalizar a S3, ffmpeg, …
        console.log('video:', msg.duration, 's', 'round note?', msg.ptv);
    }
    if (msg instanceof wa.Message.Audio) {
        console.log('voice note?', msg.ptt, 'waveform points:', msg.waveform.length);
    }
    if (msg instanceof wa.Message.Sticker) {
        console.log('sticker animated?', msg.animated);
    }
    if (msg instanceof wa.Message.Document) {
        console.log('file:', msg.name, msg.pages, 'pages', msg.size, 'bytes');
    }
    if (msg instanceof wa.Message.Location) {
        console.log('at', msg.lat, msg.lng, msg.name, msg.address, 'live?', msg.live, msg.link);
    }
    if (msg instanceof wa.Message.Poll) {
        console.log('question:', msg.caption(), 'options:', msg.options);
    }
    if (msg instanceof wa.Message.VCard) {
        console.log('contacts:', msg.contacts);
    }
    if (msg instanceof wa.Message.Event) {
        console.log('event:', msg.name, '@', msg.start);
    }
    if (msg instanceof wa.Message.Product) {
        console.log('product:', msg.name, msg.price, msg.currency, 'pid', msg.pid);
    }
    if (msg instanceof wa.Message.Invite) {
        console.log('invite:', msg.name, msg.group, msg.code, msg.expires_at);
    }
});
```

La vía rápida es `msg.type`, un getter síncrono:

```typescript title="switch-type.ts"
switch (msg.type) {
    case 'text':     break;
    case 'image':    break;
    case 'video':    break;
    case 'audio':    break;
    case 'sticker':  break;
    case 'document': break;
    case 'location': break;
    case 'poll':     break;
    case 'vcard':    break;
    case 'event':    break;
    case 'product':  break;
    case 'invite':   break;
}
```

---

## Propiedades

| Propiedad    | Tipo                                                              | Descripción                                                                                      |
| ------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `id`         | `string`                                                          | Identificador del mensaje (`key.id` en baileys).                                                 |
| `cid`        | `string`                                                          | Chat al que pertenece: el JID del teléfono cuando se conoce; si no, el LID o el id del grupo.   |
| `mid`        | `string \| null`                                                  | Identificador del mensaje citado, o `null`.                                                      |
| `from`       | `string`                                                          | JID del autor: el del teléfono cuando la llave lo trae; si no, el LID.                           |
| `me`         | `boolean`                                                         | `true` cuando la cuenta autenticada es la autora.                                                |
| `type`       | `'text' \| 'image' \| 'video' \| 'audio' \| 'sticker' \| 'document' \| 'location' \| 'poll' \| 'vcard' \| 'event' \| 'product' \| 'invite'` | Tipo del mensaje. |
| `mime`       | `string`                                                          | `text/plain` en texto y productos, `application/json` en encuesta/ubicación/tarjeta/evento/invitación, el MIME real en media. |
| `status`     | `'error' \| 'pending' \| 'sent' \| 'delivered' \| 'read' \| 'played'` | Estado de entrega; un `error` posterior manda sobre cualquier avance.                       |
| `reason`     | `string \| null`                                                  | Motivo del rechazo cuando `status` es `error`: `restricted` (WhatsApp limitó la cuenta y bloquea chats nuevos), `invalid-session`, o el código crudo. |
| `mentioned`  | `boolean`                                                         | `true` cuando la cuenta está mencionada en el cuerpo (compara JID y LID).                        |
| `edited`     | `boolean`                                                         | `true` cuando el timeline guarda una edición posterior.                                          |
| `once`       | `boolean`                                                         | `true` cuando es de una sola vista o reproducción; `content()` igual devuelve su binario.       |
| `expires_at` | `string \| null`                                                  | Vencimiento de un mensaje temporal en ISO, o `null`; en un `Invite`, el vencimiento de la invitación. |
| `revoked_at` | `string \| null`                                                  | Cuándo se eliminó para todos, en ISO, o `null`. El mensaje queda para que la interfaz muestre *se eliminó este mensaje*. |
| `business`   | `string \| null`                                                  | Negocio verificado que firma el mensaje, o `null`.                                               |
| `created_at` | `string`                                                          | Fecha de creación en ISO.                                                                        |

!!! danger "`status: 'error'` con `reason: 'restricted'` no se arregla reintentando"
    Es el código **463**: WhatsApp limitó la cuenta y le impide abrir chats nuevos, mientras los
    chats ya establecidos siguen funcionando.

---

## Métodos

Cada valor que la cuenta también puede cambiar es un único método: lee sin argumento y escribe con
uno. Lo que la cuenta no puede cambiar rechaza con `UNAUTHORIZED`.

### `caption()` / `caption(value)`

```typescript
caption(): string
caption(value: string): Promise<string>
```

El texto o el pie del media según la última edición (la pregunta en una encuesta, la descripción en
un evento, el comentario de una ubicación —vacío si no tiene—, el cuerpo o la descripción en un
producto, el texto escrito con una invitación a un grupo). Con texto edita un mensaje **tuyo** de tipo
`text`, `image` o `video` dentro de los 15 minutos que WhatsApp permite editar; cualquier otro, o una
edición posterior, rechaza con `UNAUTHORIZED`.

### `forward()` / `forward(target)`

```typescript
forward(): boolean
forward(target: Chat | Contact | string): Promise<Message>
```

Sin argumento, si llegó reenviado. Con un destino —un `Chat`, un `Contact` o cualquier
identificador— lo reenvía allí y devuelve el `Message` reenviado, que se guarda como cualquier
mensaje enviado.

### `seen()` / `seen(true)`

```typescript
seen(): boolean
seen(value: true): Promise<boolean>
```

Sin argumento, si ya lo leyeron (`status` es `read` o `played`). Con `true` lo acusa leído y pone la
cuenta en línea, como [`chat.seen()`](chat.es.md#seen-seenfalse). Marcar como no leído sólo existe
para el chat entero: `chat.seen(false)`.

### `starred()` / `pinned()`

```typescript
starred(): boolean
starred(value: boolean): Promise<boolean>
pinned(): boolean
pinned(value: boolean, days?: 1 | 7 | 30): Promise<boolean>
```

Leen o cambian si el mensaje está destacado, o fijado en el chat por 1, 7 (por defecto) o 30 días.
Fijar en un grupo que no se lo permite a la cuenta rechaza con `UNAUTHORIZED`.

### `reactions()` / `reactions(emoji)`

```typescript
reactions(): { emoji: string; count: number }[]
reactions(emoji: string): Promise<boolean>
```

Sin argumento, las reacciones vigentes agrupadas por emoji —la última de cada autor—. Con un emoji
reacciona, y `''` retira la reacción; en un chat que no se lo permite a la cuenta rechaza con
`UNAUTHORIZED`.

### `delete(all?)`

```typescript
delete(all?: boolean): Promise<boolean>
```

`delete()` elimina el mensaje sólo para ti y lo saca del motor. `delete(true)` lo elimina para todos
cuando es tuyo —queda en su sitio con `revoked_at`—; en un mensaje ajeno lo elimina sólo para ti.

### `content()` / `stream()`

```typescript
content(): Promise<Buffer>
stream(): Promise<Readable>
```

El contenido. El media recibido no se descarga al llegar: devuelve el binario guardado o lo
descarga en la primera llamada —pidiendo a WhatsApp el reenvío si caducó— y lo guarda; **lanza** si
no se puede descargar. `stream()` entrega lo guardado o, si falta,
la descarga mientras llega, sin acumularla en memoria ni guardarla: para guardarla está `content()`.
Los mensajes de una sola vista también devuelven su binario: `once` dice si lo es. Los demás tipos
lo derivan del timeline:

| Tipo                                          | Contenido                                  |
| --------------------------------------------- | ------------------------------------------ |
| `text`                                        | Texto UTF-8.                               |
| `image` / `video` / `audio` / `sticker` / `document` | Binario descifrado.                 |
| `location`                                    | JSON `{ lat, lng, name, address }`.        |
| `poll`                                        | JSON `{ content, options: [{ content }] }`. |
| `vcard`                                       | Las vCard crudas.                          |
| `event`                                       | JSON del mensaje del evento.               |
| `product`                                     | La descripción del producto.               |
| `invite`                                      | JSON `{ group, name, code, expires_at, caption }`. |

### `author()` / `chat()` / `message()` / `mentions()`

```typescript
author(): Promise<Contact>
chat(): Promise<Chat>
message(): Promise<Message | null>
mentions(): Promise<Contact[]>
```

Puentes al autor, al chat (guardado o mínimo), al mensaje **citado** cuando hay `mid`, y a los
contactos mencionados en el cuerpo. `caption()` conserva el `@<id>` crudo de cada mención:
reemplazarlo por el nombre le toca a quien lo muestra.

### `receipts(offset?, limit?)`

```typescript
receipts(offset?: number, limit?: number): Promise<Receipt[]>
// Receipt = { contact: Contact; status: 'delivered' | 'read' | 'played'; delivered_at: string | null; read_at: string | null; played_at: string | null }
```

Los acuses por destinatario de un mensaje propio, del más reciente al más antiguo: el contacto en un
1:1, cada participante en un grupo, con el nivel mayor que alcanzó cada uno y cuándo llegó cada
nivel, en ISO. En los grupos WhatsApp manda la reproducción como lectura, así que allí no hay
`played`; los acuses de los demás dispositivos propios no cuentan. Cada nivel nuevo emite además
`message:receipt`.

```typescript title="receipts.ts"
for (const { contact, status, read_at } of await msg.receipts()) console.log(contact.name, status, read_at);
wa.on('message:receipt', (msg, chat, contact, status) => console.log(contact.name, status, msg.id));
```

### `sub(handler)`

```typescript
sub(handler: (event: { name: 'updated' | 'deleted' | 'reacted' | 'seen' | 'played'; payload: Message; emoji?: string; contact?: Contact }) => void): () => void
```

Se suscribe a lo que le pasa a este mensaje: cambia, se elimina para todos, recibe una reacción
—con `emoji` y `contact`—, lo leen o reproducen su audio. En un grupo la lectura llega por los acuses
y `seen` se avisa una vez, con el primero. Devuelve la función que desuscribe.

### `metadata()`

```typescript
metadata(): Promise<Record<string, unknown>>
metadata(key: string): Promise<unknown>
metadata(key: string, value: unknown): Promise<Record<string, unknown>>
metadata(patch: Record<string, unknown>): Promise<Record<string, unknown>>
```

Valores de la integración bajo `/chat/<cid>/message/<mid>/metadata`, igual que
[`contact.metadata()`](contact.es.md#metadata).

---

## Envíos

`Contact`, `Chat` y `Message` extienden una clase base, `Sender`: cada una dice qué es y a qué chat
pertenece, y con eso la base resuelve los envíos —como estáticos reciben el chat, en la instancia lo
toman de ella—, `typing()`, `recording()` y `metadata()`. Desde un `Contact` el envío va a su chat
1:1; desde un `Message` va a su chat y lo **cita**.

```typescript title="send.ts"
await wa.Chat.text(cid, 'hola');                       // estático: cualquier chat, creado si falta
await chat.text('hola');                               // instancia: este chat
await msg.text('pong');                                // respuesta: cita msg
await wa.Message.text(cid, 'hola', { mid });           // los mismos estáticos están en wa.Message
```

| Método                        | Contenido                                                | Opciones propias                             |
| ----------------------------- | -------------------------------------------------------- | -------------------------------------------- |
| `text(cid?, caption, extra?)` | `string`                                                 | —                                            |
| `image(cid?, buf, extra?)`    | `Buffer`                                                 | `caption?`, `mimetype?`, `sticker?`, `pack?`, `author?` |
| `video(cid?, buf, extra?)`    | `Buffer`                                                 | `caption?`, `mimetype?`, `gif?`, `ptv?`      |
| `audio(cid?, buf, extra?)`    | `Buffer`                                                 | `ptt?` (por defecto `true`)                  |
| `document(cid?, buf, extra)`  | `Buffer`                                                 | `file_name`, `mimetype?`, `caption?`         |
| `location(cid?, loc, extra?)` | `{ lat, lng, name?, address? }`                          | —                                            |
| `poll(cid?, input, extra?)`   | `{ content, options: [{ content }] }`                    | `multiple?`                                  |
| `vcard(cid?, contacts, extra?)` | `({ name, phone } \| string)[]` — un texto es una vCard enviada tal cual, con el nombre de su `FN` | —      |
| `event(cid?, data, extra?)`   | `{ name, caption?, start, end?, place?: { lat, lng, name?, address? } }` | —                            |

`cid` sólo existe en los estáticos. Cada envío devuelve el `Message` creado, ya de la subclase
correcta; rechaza con `ERR_INVALID_CHAT` cuando el chat no se puede resolver y con `ERR_SEND_FAILED`
cuando WhatsApp no devuelve el mensaje enviado.

```typescript title="options.ts"
interface Extra {
    mid?: string;                                  // cita ese mensaje
    once?: boolean;                                // una sola vista o reproducción
    expiration?: 86_400 | 604_800 | 7_776_000;     // segundos para que desaparezca
    mentions?: (Contact | string | number)[];      // a quién se refiere cada `@<teléfono>` del texto
}
```

!!! info "Stickers"
    `image(buf, { sticker: true })` envía un sticker. WhatsApp sólo acepta WebP: otro formato se
    convierte a WebP de 512×512 con `sharp` cuando está instalado, un GIF con todos sus cuadros, y
    sin él el envío rechaza con `ERR_STICKER_LIB`. `sharp` sigue siendo una dependencia opcional.
    `pack` y `author` quedan en el EXIF que WhatsApp lee del sticker, y `sticker.pack()` los lee
    como `{ name, author }`, `''` cuando no los trae, descargando el sticker una sola vez.
    `mimetype` etiqueta una imagen o un video; sin él baileys envía `image/jpeg` o `video/mp4`.

!!! info "Menciones: escribe el teléfono, la librería lo traduce"
    Escribe `@<teléfono>` en el texto y pasa las mismas personas en `mentions`. En un grupo que
    direcciona a sus miembros por LID, la librería reescribe cada `@` al LID, así el `mentioned` del
    receptor es `true` y `mentions()` resuelve los contactos.

---

## Estáticos (`wa.Message.*`)

| Estático            | Firma                                                                  |
| ------------------- | ---------------------------------------------------------------------- |
| `wa.Message.get`    | `(cid, mid) => Promise<Message \| null>`                               |
| `wa.Message.list`   | `(cid, offset?, limit?) => Promise<Message[]>` (por defecto `0, 50`)   |
| `wa.Message.delete` | `(cid, mid, all?) => Promise<boolean>`                                 |

Además de los envíos de [Envíos](#envios). Lo demás se hace sobre la instancia:
`(await wa.Message.get(cid, mid))?.reactions('👍')`.

---

## Encuestas

`Poll.options` expone cada opción con su conteo de votos en vivo, `votes()` desglosa el resultado
por votante —`contact` es el JID del votante, el del teléfono cuando se conoce— y `select()` emite
un voto desde la cuenta autenticada; `select([])` lo retira. `multiple` sale del
`selectableOptionsCount` de la encuesta: WhatsApp manda `1` en las de una sola respuesta.

```typescript title="poll.ts" hl_lines="12 19"
const sent = await wa.Message.poll(cid, {
    content: "What's for lunch?",
    options: [{ content: 'Pizza' }, { content: 'Tacos' }, { content: 'Ramen' }],
});

wa.on('message:updated', async (msg) => {
    if (msg instanceof wa.Message.Poll) {
        for (const option of msg.options) {
            console.log(option.name, '->', option.count);   // { name, count }
        }
        for (const vote of await msg.votes()) {
            console.log(vote.contact, 'voted', vote.name);  // { name, contact }
        }
    }
});

if (sent instanceof wa.Message.Poll) {
    await sent.select(0);        // opción única
    await sent.select([0, 2]);   // solo cuando `multiple === true`; si no, ERR_POLL_OPTION
}
```

`select()` rechaza con `ERR_POLL_OPTION` con un índice fuera de rango o con varios en una encuesta
de opción única, y con `ERR_POLL_SECRET` cuando el mensaje no trae el secreto con que se
cifra el voto.

!!! info "Los votos entrantes se descifran por ti"
    Los votos viajan cifrados. El cliente suma cada `pollUpdateMessage` al timeline de la encuesta
    tal como lo emitió baileys, junto con el voto ya descifrado, y emite `message:updated`; `options`
    y `votes()` leen lo descifrado —sólo un voto que no se pudo descifrar al llegar se reintenta al
    leer— y cuentan el último voto de cada votante por su hora de envío. Cada voto descifrado emite
    además `message:voted` una vez, con el votante y los nombres de las opciones elegidas (una lista
    vacía retira el voto); la respuesta a un evento emite `message:responded` con `'yes'`, `'no'` o
    `'maybe'` y los acompañantes.

---

## Ubicación

`Location` cubre tanto los pines estáticos (`locationMessage`) como las ubicaciones en vivo
(`liveLocationMessage`); `live` los distingue, `name` y `address` describen el lugar cuando el pin
los trae —`null` si no, y siempre en una ubicación en vivo—, `caption()` es el comentario escrito con
el pin y `link` es la URL de Google Maps con el punto marcado.

```typescript title="location.ts"
await wa.Message.location(cid, { lat: 19.4326, lng: -99.1332, name: 'Palacio de Bellas Artes', address: 'Av. Juárez S/N, Centro, CDMX' });

wa.on('message:created', (msg) => {
    if (msg instanceof wa.Message.Location && msg.live) {
        console.log('live location ->', msg.lat, msg.lng, msg.link);
    }
});
```

!!! warning "El envío siempre es un pin estático"
    La API de envío recibe `{ lat, lng, name?, address? }`: emitir una ubicación *en vivo* no está soportado. En
    una ubicación en vivo recibida, `lat` y `lng` son las coordenadas del mensaje tal como llegó.

---

## Audio

`ptt` distingue las notas de voz de los archivos de audio, `waveform` devuelve los puntos de
amplitud 0-100 del protocolo, listos para pintar, y `played()` dice si ya se reprodujo;
`played(true)` lo acusa —quien lo mandó ve el micrófono azul— y pone la cuenta en línea, como
`seen(true)`.

```typescript title="audio.ts"
import { readFileSync } from 'node:fs';

await wa.Message.audio(cid, readFileSync('./note.ogg'));                  // nota de voz (por defecto)
await wa.Message.audio(cid, readFileSync('./song.mp3'), { ptt: false });  // archivo de audio

wa.on('message:created', async (msg) => {
    if (msg instanceof wa.Message.Audio) {
        console.log(msg.ptt ? 'voice note' : 'audio file', msg.duration, 's');
        console.log(msg.waveform);   // number[]
        if (msg.played() === false) await msg.played(true);
    }
});
```

---

## Previews de texto

```typescript title="preview.ts"
if (msg instanceof wa.Message.Text) {
    const card = msg.preview;
    if (card) {
        console.log(card.link, card.name, card.content, card.thumb?.length);
    }
}
```

`preview` es `null` cuando el mensaje no trae metadata de enlace.

---

## Eventos de calendario

```typescript title="event.ts"
if (msg instanceof wa.Message.Event) {
    console.log(msg.name);       // título del evento
    console.log(msg.caption());    // descripción
    console.log(msg.start);      // ISO UTC
    console.log(msg.end);        // ISO UTC | null
    console.log(msg.canceled);   // boolean
    console.log(msg.link);       // enlace de unión ('' si no hay)
    console.log(msg.place);      // { lat, lng, name, address } | null
}
```

`going` cuenta a los asistentes confirmados, acompañantes incluidos, y `attendees()` lista cada
respuesta con el nombre del contacto, en orden de llegada: `{ name, contact, response: 'yes' | 'no' |
'maybe', guests }`, donde `contact` es el JID del asistente —el del teléfono cuando se conoce—.
`select(value, guests?)` responde desde la cuenta con `'yes'`, `'no'` o `'maybe'`, más acompañantes
cuando el evento los admite; rechaza con `ERR_EVENT_OPTION` con una respuesta desconocida o
acompañantes que no corresponden —con `'no'` o en un evento sin acompañantes— y con
`ERR_EVENT_SECRET` cuando el mensaje no trae el secreto con que se cifra la respuesta. Que el
teléfono muestre la respuesta enviada desde esta librería aún no está verificado. Las
respuestas llegan cifradas y se suman a su timeline tal como
las emitió baileys, junto con la respuesta descifrada con el secreto del evento al llegar, y emiten
`message:updated` sobre el `Event`; sólo una respuesta que no se pudo descifrar entonces se reintenta
al leer.

```typescript title="attendees.ts"
wa.on('message:updated', async (msg) => {
    if (msg instanceof wa.Message.Event) {
        console.log(msg.going, 'going');
        for (const entry of await msg.attendees()) console.log(entry.name, entry.response, entry.guests);
    }
});

if (msg instanceof wa.Message.Event) await msg.select('yes', 1);   // asiste, con un acompañante
```

!!! tip "Payloads de eventos"
    Los listeners de `message:*` reciben `(msg, chat, wa)` y `msg` ya es instancia de la subclase
    correcta, así que `instanceof` funciona sin discriminación manual.

---

## Invitaciones a grupos

Un `wa.Message.Invite` es una invitación a un grupo: la que llega por mensaje y la que la cuenta
envía con [`chat.invite(...who)`](chat.es.md#invite-invitewho-revoke) a quien su privacidad no deja
agregar. `group` es el JID del grupo, `name` el nombre del grupo —`''` si no viajó—, `code` el código
de la invitación y `expires_at` su vencimiento en ISO, o `null` si no vence: en una invitación
`expires_at` es el de la invitación, no el del mensaje temporal. `caption()` es el texto escrito con
ella, `''` si no tiene, y `content()` el JSON `{ group, name, code, expires_at, caption }`. Los
getters leen la última versión del timeline: aceptarla con [`wa.Chat.join(msg)`](chat.es.md) la deja
vencida, con `code` `''` y `expires_at` `null`, como en WhatsApp. Una invitación recibida, fuera del
historial, también emite `chat:invited` justo después de `message:created`; una propia no. Editarla
rechaza con `UNAUTHORIZED`.

```typescript title="invite.ts"
wa.on('message:created', async (msg) => {
    if (msg instanceof wa.Message.Invite && !msg.me) {
        console.log(msg.name, msg.group, msg.code, msg.expires_at, msg.caption());
        await wa.Chat.join(msg);   // la acepta: desde ahora code '' y expires_at null
    }
});
```

---

## Productos

Un `wa.Message.Product` es la tarjeta que una cuenta Business comparte desde su catálogo. Tiene la
misma superficie que el producto del catálogo ([`wa.Product`](catalog.es.md)), con `pid` para el
producto e `id` para el mensaje, e `instanceof wa.Product` también es `true` para ella. `thumb()` es
la miniatura embebida en la tarjeta y `photo()` la portada del producto en el catálogo del negocio,
ambas como Buffer, vacío si no hay; siguen siendo métodos, como en el producto del catálogo, que las
descarga. `hidden` siempre es `false`, porque la tarjeta solo viaja mientras el producto es visible. `status`
es el estado de entrega heredado, `caption()` el cuerpo de la tarjeta o la descripción, y `content()`
la descripción. `catalog()` trae el catálogo que lo publica —el negocio sale del `businessOwnerJid`
de la tarjeta, o de su autor cuando la tarjeta no lo trae—, o `null` cuando el producto ya no está
publicado; [`wa.Catalog.product(uid, pid)`](catalog.es.md) trae el producto en sí.

```typescript title="product.ts"
if (msg instanceof wa.Message.Product) {
    console.log(msg.name, msg.price, msg.currency);                // 'Camisa', 15.5, 'USD'
    console.log(msg.id, msg.pid, msg.sku, msg.link);               // id del mensaje, id del producto, sku, enlace
    console.log(msg.caption(), (await msg.content()).toString());    // cuerpo o descripción; descripción
    console.log((await msg.thumb()).length, (await msg.photo()).length, msg.hidden); // Buffers, false
    const catalog = await msg.catalog();                           // Catalog | null
}
```

!!! note "Solo recepción"
    Enviar tarjetas de producto y editar el catálogo no forman parte de la API: WhatsApp no
    respondió esas peticiones desde un dispositivo vinculado durante la verificación, así que no se
    publican.
