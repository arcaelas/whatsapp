# Changelog

All notable changes to `@arcaelas/whatsapp` will be documented in this file.

## [9.0.4] - 2027-01-02

### Added

- **Tipo `invite`**: una invitación a un grupo —la que llega por mensaje y la que envía `chat.invite(...who)`— deja de leerse como un texto y llega como `wa.Message.Invite`, con `type` `'invite'` y `mime` `application/json`. Expone `group` (el JID del grupo), `name` (el nombre del grupo, `''` si no viajó), `code` (`''` si no lo trae), `expires_at` (el vencimiento de la invitación en ISO, o `null`; en esta subclase reemplaza al del mensaje temporal) y su texto en `caption()`, `''` si no tiene. `content()` devuelve el JSON `{ group, name, code, expires_at, caption }`, como `Poll` y `Event`. Los getters leen la última versión del timeline, así que tras `wa.Chat.join(msg)` quedan `code` `''` y `expires_at` `null`, como en WhatsApp. `chat:invited` sale igual que antes, con un `Invite` en `message`, y el paquete exporta el tipo `Invite`. Una invitación ya no es `instanceof wa.Message.Text` y editarla con `caption(value)` rechaza con `UNAUTHORIZED`.
- **Stickers con paquete y autor**: `image(buf, { sticker: true, pack, author })` escribe el paquete y el autor en el EXIF del WebP, el que WhatsApp muestra al tocar el sticker, en lugar del que traía. `sticker.pack()` los lee como `{ name, author }`, `''` cuando no los trae, y descarga el sticker si aún no está guardado; el sticker enviado ya queda guardado.
- **GIF animado como sticker**: un GIF se convierte a WebP animado con todos sus cuadros, no sólo el primero, y el envío avisa `isAnimated` a WhatsApp.
- **`mimetype` en `image()` y `video()`**: etiqueta la imagen o el video con su formato real; sin él baileys envía `image/jpeg` o `video/mp4`, como antes.
- **`contact:removed`** `(contact, chat, wa)`: avisa que un contacto salió de la agenda —desde el teléfono o con `contact.rename(null)`—, justo antes del `contact:updated` que ya salía, con la ficha sin su nombre de agenda. Sale una vez por baja, aunque llegue el eco de la propia, y sólo cuando la ficha tenía nombre de agenda; lo que ya se emitía no cambia. `contact.sub()` lo avisa como `removed` y `ContactEvent` suma `removed`.

## [9.0.3] - 2026-12-31

### Fixed

- **El voto propio aparece en el teléfono**: `poll.select()` envía el voto con el nodo `<meta polltype="vote">` que pone WhatsApp Web. Sin él WhatsApp aceptaba el voto y el teléfono nunca lo mostraba, con cualquier combinación de destino e identidad; con él se ve por número y por LID. Se retira la advertencia de la documentación que atribuía el fallo a votar desde un dispositivo vinculado.

## [9.0.2] - 2026-12-31

### Added

- **`feed:reacted`** `(feed, emoji, contact, wa)`: avisa la reacción a un estado con el emoji —`''` cuando se retira— y quien reaccionó —la cuenta propia en el eco de `feed.reactions(emoji)`—, en el mismo orden que `message:reacted` sin el chat. Sale junto a `feed:updated`, que no cambia; la misma reacción repetida no se avisa dos veces y marcar un estado como visto no lo emite. `feed.sub()` lo avisa como `reacted`, con `emoji` y `contact`, igual que `msg.sub()`, y `FeedEvent` suma `reacted`.

## [9.0.1] - 2026-12-29

### Added

- **`history:synced`**: se emite una vez por conexión cuando terminan las notificaciones pendientes y, en la primera conexión tras vincular, el historial reciente. Los mensajes en vivo que llegan antes —los pendientes y los propios incluidos— esperan en orden de llegada y se emiten justo después; sin señal, la puerta se abre sola tras 30 s sin bloques de historial ni mensajes pendientes.
- **`wa.close({ silent? })`**: cuelga el socket y deja de reconectar sin desvincular; `connect()` vuelve a abrir la misma sesión. `disconnect()` sigue desvinculando.
- **`chat:presence`** `(chat, contact, action, wa)`, junto a `contact:presence`; `chat.sub()` en un grupo pide la presencia del grupo, la vuelve a pedir en cada reconexión y avisa quién en `contact`.
- **Acuses por destinatario**: `msg.receipts()` y `feed.receipts()` devuelven `{ contact, status, delivered_at, read_at, played_at }` de cada destinatario de un mensaje propio o de quien vio un estado propio, guardados bajo `<ruta>/receipt/<jid>`; `message:receipt` avisa cada nivel nuevo y `feed:viewed` la primera vista de un estado propio.
- **Invitaciones a grupos**: `chat:invited` `(chat, inviter, { code, expires_at, message }, wa)` al recibir una invitación por mensaje; `wa.Chat.join(message)` la acepta; `chat.invite(...who)` agrega y envía la invitación por mensaje a quien su privacidad no deja agregar.
- **`chat.leave()`**: sale del grupo conservando el chat y sus mensajes.
- **`contact.rename(null)`** saca al contacto de la agenda con `removeContact`, la inversa de guardarlo. La baja que llega del teléfono ahora también se procesa, y los dos sentidos dejan lo mismo —la ficha sin su nombre de agenda, y el chat 1:1 también cuando lo mostraba; ficha, chat y mensajes se conservan— y emiten lo mismo: `contact:updated` y, si el chat cambió, `chat:updated` y `chat:changed` con `name`.
- **Eventos de motivo**, junto a `message:updated` y `chat:updated`: `message:edited`, `message:pinned`, `message:unpinned`, `message:voted` (votante y nombres de las opciones), `message:responded` (respuesta e invitados) y `chat:changed` con `name`, `description`, `photo`, `announce`, `restrict`, `ephemeral`, `unread` o `cleared`.
- **vCard en texto**: `vcard()` acepta el texto de una vCard y lo envía tal cual, con el nombre de su `FN`; `VCard.contacts[]` expone `email`.
- **Silencio para siempre**: `chat.muted(true)`; se lee como la fecha más lejana de `Date`, también cuando se puso desde el teléfono.
- **Reacciones a estados ajenos**: `feed.reactions(emoji)` reacciona y `''` retira; `feed.reactions()` las lee.
- Se exportan los tipos `ChatChange`, `Receipt` e `Invitation`.

### Changed

- **El historial se guarda en silencio**: los mensajes de `messaging-history.set` ya no emiten `message:created` ni `message:forwarded`.
- **El media no se descarga al llegar**, ni en mensajes ni en estados: `content()` lo descarga la primera vez y lo guarda; `stream()` no cambia.
- **Los mensajes que no se pudieron descifrar no se guardan ni se anuncian**: todo stub `CIPHERTEXT` sin contenido —«Message absent from node», «Bad MAC» o cualquier otro— se omite, conservando el mapeo LID ↔ teléfono que trae; el reenvío o el reintento con el mismo id se guarda bajo el chat del teléfono, aunque llegue sin `remoteJidAlt`, y se anuncia por la puerta de la conexión como cualquier mensaje en vivo.
- **`connect()` usa la versión de WhatsApp Web** que publica web.whatsapp.com y, si no responde, la de baileys.

## [9.0.0] - 2026-09-27

### Breaking

- **El engine guarda el raw de WhatsApp tal cual.** Contactos y chats son el `Contact` y el `Chat` de baileys; cada mensaje, estado y colección de catálogo es un timeline: el arreglo de raws exactamente como los emitió baileys, en orden de llegada y sin sobre —el mensaje, los mensajes que lo refieren (reacción, pin, edición, retiro, voto y asistencia, cifrados), cada `messages.update`, cada recibo—, y cada getter busca en reversa el último raw que define su valor. La librería ya no traduce ni reescribe documentos: un campo nuevo de baileys no se pierde y subir de versión no exige migrar. Los documentos escritos por 8.x no se leen y no hay migración.
- **Las entidades se construyen con su raw.** `new wa.Contact(raw)`, `new wa.Chat(raw)`, `new wa.Message(timeline)`, `new wa.Feed(timeline)`, `new wa.Catalog(timeline)`, `new wa.Product(timeline)`: cada clase vive dentro de su factory con el raw en un campo privado. `Contact`, `Chat`, `Message`, `Text`, `Image`, `Video`, `Audio`, `Sticker`, `Document`, `Location`, `Poll`, `VCard`, `Event`, `Feed`, `Catalog`, `Product` y `Account` se exportan como tipos; para `instanceof` se usa `wa.Message.Text`, `wa.Message.Poll`, etc.
- **`watch()` pasa a `sub()`** en `Contact`, `Chat` y `Message`; el aviso `read` de un mensaje pasa a llamarse `seen`, y los tipos `ChatWatch`, `ContactWatch` y `MessageWatch` salen: cada entidad exporta su `ContactEvent`, `ChatEvent`, `MessageEvent` o `FeedEvent`.
- **`Contact`** vive en `src/lib/contact.ts` como export por defecto (`contact`) y sólo depende de la sesión y de baileys. `id` es el JID completo —el del teléfono cuando se conoce, el LID si no—, el mismo formato que `chat.id` y `msg.from`; `phone` sale del JID y es `null` mientras el LID no se mapee. `content()` lee la biografía de WhatsApp a lo sumo una vez cada 24 horas —WhatsApp no avisa cuando cambia— y la guarda en el engine bajo `/contact/<id>/bio` con la hora de la consulta; si cambió emite `contact:updated` y, sin red, devuelve la guardada; `content(value)` cambia la propia; `photo()` devuelve la foto como Buffer y `photo(value)` cambia o quita la propia; en otro contacto los dos rechazan con `UNAUTHORIZED`. `catalog()` es un método. `sub()` es síncrono y avisa `created`, `updated`, `deleted` y la presencia —`online`, `offline`, `typing`, `recording`—; el getter `seen` guarda la última conexión que entrega la presencia, y cada suscripción queda en un pool por contacto que vuelve a pedir la presencia en cada `connected`, sin registrar dos veces el mismo handler. `metadata()` es polimórfico: `metadata()`, `metadata(key)`, `metadata(key, value)` y `metadata(patch)`. Salen `jid`, `lid`, `business()`, `block()`, `blocked()` —pasa a `Chat`— y `wa.Contact.blocked()`. `wa.Contact.get(lid)` encuentra la ficha guardada de un LID todavía sin mapear, no guarda la ficha de un número que sólo consulta —nace con su chat o su primer mensaje— y rechaza ante un fallo de red en vez de devolver `null`, que queda sólo para «no está en WhatsApp»; `online()` sin argumento devuelve la última presencia que llegó del contacto, y `catalog()` no guarda un catálogo vacío cuando el contacto no es negocio o WhatsApp no responde; `rename(name)` se refleja en `name` de inmediato.
- **`Account` y `wa.account()` salen: la cuenta es un contacto.** `await wa.me()` devuelve el `Contact` propio. `rename(name)` cambia en él el nombre público y en otro contacto el nombre de agenda, igual que `chat.name(value)` en su 1:1, que ahora también lo deja en la ficha del contacto; `online(value)`, `content(value)` y `photo(value)` sólo funcionan en él y en otro contacto rechazan con `UNAUTHORIZED`. Publicar un estado pasa de `account.post()` a `wa.Feed.create()`.
- **`Chat`** vive en `src/lib/chat.ts` como export por defecto (`chat`) y sólo depende de la sesión y de baileys. Cada valor que la cuenta puede cambiar es un único método que lee sin argumento y escribe con uno: `name()`, `content()`, `photo()`, `archived()`, `pinned()`, `muted()`, `blocked()`, `ephemeral()`, `announce()` y `restrict()`; salen `rename()`, `describe()`, `picture()`, `archive()`, `pin()`, `mute()`, `promote()` y `demote()`, que pasan a `admin(value, ...who)`. En un 1:1, `name(value)` guarda al contacto en la agenda y `members()` devuelve el contacto y la cuenta. Lo que la cuenta no puede hacer —un método de grupo en un 1:1, sin permiso o fuera del grupo— rechaza con `UNAUTHORIZED` en vez de devolver `false`, `null` o `0`. `wa.Chat.get()` devuelve `null` si el chat no está guardado. `id` es el JID completo —`…@s.whatsapp.net` en un 1:1, `…@g.us` en un grupo, el LID si no está mapeado— en vez del teléfono sin sufijo, el mismo formato que `contact.id` y `msg.cid`. `sub()` es síncrono y avisa `created`, `updated`, `deleted`, `message`, `joined`, `left`, `promoted`, `demoted` y `presence`. `metadata()` es polimórfico como el de `Contact`. `delete()` en un grupo espera el aviso de salida, así el chat no vuelve como sólo lectura. `seen(false)` marca el chat como no leído, y `typing(true)`, `recording(true)` y `seen()` ponen la cuenta en línea y a los 30 s sin actividad la anuncian no disponible, como WhatsApp Web, así se actualiza su última conexión.
- **`WhatsApp` vive en `src/lib/whatsapp.ts`** y comparte con las entidades una sesión que cada reconexión actualiza con su socket: las clases (`wa.Contact`, `wa.Chat`…) se publican en la primera conexión y conservan su identidad entre reconexiones, y cada entidad lee el socket activo en el momento de usarlo.
- **`Sender` es la base de `Contact`, `Chat`, `Message` y `Feed`** (`src/lib/sender.ts`, export por defecto `sender`): cada entidad dice por `[route]` qué es —`{ type, cid, mid? }`— y la base resuelve con eso los envíos —`text`, `image`, `video`, `audio`, `document`, `location`, `poll`, `vcard` y `event`, como estáticos que reciben el chat y en la instancia sin él—, `typing()`, `recording()` y `metadata()`. `wa.Chat.text(cid, …)` o `chat.text(…)` envían al chat —que queda creado si no existía—, `person.text(…)` a su chat 1:1 y `msg.text(…)` responde citando ese mensaje. Las opciones de todo envío son `{ mid, once, expiration, mentions }`. `sticker()` sale: `image(buf, { sticker: true })` envía el sticker y convierte a WebP con `sharp` si está instalado, o rechaza con `ERR_STICKER_LIB`. Todo envío devuelve el `Message` o rechaza.
- **`Message`** vive en `src/lib/message.ts` como export por defecto (`message`) y lee el socket activo en cada uso. Cada valor que se puede cambiar es un método que lee sin argumento y escribe con uno: `caption()` —editar pasa de `edit()` a `caption(value)`—, `forward()` —sin argumento dice si llegó reenviado, con destino devuelve el `Message` reenviado—, `seen()`, `starred()`, `pinned()` y `reactions()` —reaccionar pasa de `react()` a `reactions(emoji)`—. `revoked_at` sigue siendo la fecha ISO del retiro o `null`, y salen `revoked`, `read`, `forwarded`, `star()`, `pin()` y `edit()`. `caption(value)` rechaza con `UNAUTHORIZED` pasados los 15 minutos que WhatsApp permite editar, y `pinned(value)` y `reactions(emoji)` traducen el rechazo de permiso a `UNAUTHORIZED`. `mime` es `application/json` en ubicación, encuesta, tarjeta y evento, en vez de `text/json`. `Text.preview` y `thumb` pasan a getters, y `width`, `height` y `thumb` quedan sólo donde existen: imagen, video y sticker —`thumb` también en documento, y en el sticker es su PNG—; el audio ya no los tiene. Una videonota redonda (`ptvMessage`) llega como `Video` con `ptv: true` —antes llegaba como texto vacío— y un GIF es un `Video` con `ptv: false`. `Audio.play()` pasa a `played(true)`, que pone la cuenta en línea como `seen(true)`, y `played` pasa a `played()`. `Poll.select()` rechaza con `ERR_POLL_OPTION` con un índice fuera de rango o con varios en una encuesta de opción única, y con `ERR_POLL_SECRET` si el mensaje no trae el secreto del voto, en vez de devolver `false`; `select([])` retira el voto. `votes()` y `attendees()` devuelven en `contact` el JID del votante o asistente —el del teléfono cuando se conoce— en vez del teléfono sin sufijo, que con un LID sin mapear entregaba los dígitos del LID como si fueran un teléfono. `attendees()` responde `'yes' | 'no' | 'maybe'` en vez de `'going' | 'not_going' | 'maybe'`, y `Event.place` es `{ lat, lng, name, address }`. `Location.link` marca el punto (`maps?q=`) en vez de sólo centrar el mapa, y `caption()` de una ubicación es su comentario, no el nombre del lugar. `VCard.contacts[].phone` sale en E.164 desde el `waid` en vez del texto del TEL tal como se escribió. `delete(true)` sobre un mensaje ajeno lo elimina sólo para mí. `content()` del media lanza si no se puede descargar, también en uno de una sola vista. Los estáticos quedan `get`, `list`, `delete` y los envíos heredados. `sub()` avisa `updated`, `deleted`, `reacted`, `seen` y `played` —en un grupo la lectura llega por los acuses y `seen` se avisa con el primero—, y `metadata()` es polimórfico. Cada subclase se exporta como interfaz con su `type` fijo (`Image`, `Audio`…).
- **`Feed`** vive en `src/lib/feed.ts` como export por defecto (`feed`), deja de extender `Message` y extiende `Sender`: sus envíos responden el estado en el chat 1:1 del autor citándolo. Expone `id`, `from`, `me`, `type`, `mime`, `caption`, `created_at`, `expires_at`, `seen()` / `seen(true)` —reemplazan a `viewed` y `view()`—, `delete()` —retira uno propio para todos y quita uno ajeno del engine—, `content()` —lanza si no puede descargar—, `stream()`, `author()`, `sub()` y `metadata()`, y los estáticos `get(id)`, `list(offset, limit)` —los vigentes— y `create({ caption, media: { buffer, mime }, audience })`, que sin audiencia publica a la agenda —los contactos con `name`, no quien sólo escribió en un grupo—, reconoce el binario por sus primeros bytes y rechaza con `ERR_FEED_MEDIA` el que no es imagen, video ni audio o no coincide con `mime`, y guarda la audiencia en `/status/<id>/audience` para que `delete()` retire el estado a los mismos. `stream()` entrega la descarga mientras llega, sin acumularla ni guardarla. Sale `reactions()`.
- **`Catalog` es una colección del negocio** —o una sola con todos los productos cuando no tiene colecciones— y vive con `Product` en `src/lib/catalog.ts` (export por defecto `catalog` y `product`): `id`, `name`, `updated_at` —ISO, leído de la metadata al construir la instancia, `new wa.Catalog(timeline, jid, updated_at)`—, `contact()`, `products()`, `product(pid)`, `sub()`, `metadata()` polimórfico y `wa.Catalog.product(uid, pid)`. Salen `wa.Catalog.get()`, `size`, `jid`, `me`, `fetched_at` y `sync()`: lo bajado hace más de 24 horas se refresca de fondo al leerlo.
- **`Product`** usa la nomenclatura propia en sus dos formas, la del catálogo y la tarjeta que llega al chat: `pid`, `name`, `price`, `currency`, `link`, `sku`, `hidden`, `status`, `content()`, y `photo()` y `thumb()`, que devuelven la imagen como Buffer guardada en el engine en vez de una URL; en el chat `id` es el del mensaje. `instanceof wa.Product` reconoce las dos. Salen `description`, `product_id`, `retailer_id`, `url`, `owner` e `item()`.
- **`S3Engine.delete_prefix()`** deja de ser público.

### Added

- **`metadata(patch?)` en toda entidad**: valores de la integración guardados en el engine y ajenos a WhatsApp; sin argumento se leen, con un objeto se fusionan y una clave en `null` o `undefined` se borra.
- **`catalog:updated`**, cuando una descarga del catálogo trae algo distinto.
- **`contact:deleted`**, cuando la ficha guardada bajo el LID se une a la del teléfono.
- **Reacciones a estados**: se guardan tal cual en el timeline del estado y emiten `feed:updated`.
- **`wa.Feed` y `wa.Product`** se publican al conectar.
- **Ubicación con nombre y dirección:** `location(cid, { lat, lng, name, address })` envía el nombre y la dirección del lugar, y `Location` expone `name` y `address`, que `content()` incluye; `event()` acepta lo mismo en `place`.
- **`Event.select('yes' | 'no' | 'maybe', guests?)`** responde la asistencia cifrada, como el voto de una encuesta, con los acompañantes que el evento admite; rechaza con `ERR_EVENT_OPTION` o `ERR_EVENT_SECRET`.
- **Videonotas:** `video(buf, { ptv: true })` envía una videonota redonda.

### Changed

- **`FileSystemEngine` lee y escribe de forma asíncrona y sin caché**, como en 8.x: el disco no detiene el proceso, `list` lee su página en paralelo y la memoria no depende de cuánto haya guardado. Sus `read` y `write` viven en `lib/file.ts`; la escritura sigue siendo atómica.
- **`RedisEngine.unset()` recorre el subárbol nivel por nivel:** consulta todos los nodos de un nivel en una sola tanda, así vaciar un chat de 50 000 mensajes son 3 o 4 viajes a Redis en vez de 50 000.
- **Los acuses no hacen crecer el timeline.** Los recibos y los `messages.update` que sólo traen `status` reemplazan un único registro de entrega `{ key, update: { status } }` con el estado más alto —un error manda hasta que llega un avance—: un mensaje propio en un grupo grande ya no suma un raw por participante y por acuse.
- **La conexión no recorre todos los contactos y chats.** Un índice `/unmapped` guarda los LIDs de las fichas y chats sin teléfono: cada escritura de uno lo agrega y cada conexión revisa sólo esos. La primera conexión sin el índice recorre `/contact` y `/chat` una vez y lo arma, junto con `/pinned`.
- **`Message.stream()` y `Feed.stream()` transmiten de verdad:** sin binario guardado entregan la descarga mientras llega en vez de cargarla entera en memoria.
- **Los valores del proto se guardan como valores.** El `toJSON` del proto guardaba enums como nombres, longs como texto y bytes como base64; ahora quedan números y Buffers, y el raw releído se compara con los enums de baileys.
- **`blocked()` no sale a la red:** la lista de bloqueados se guarda al conectar y se mantiene con `blocklist.update`.
- **La descarga de media caducada pide el reenvío a WhatsApp** en vez de devolver un binario vacío.
- **El contenido de texto, ubicación, encuesta, tarjeta, evento y producto se deriva del timeline:** ya no se escribe un binario por mensaje, y una edición se refleja en `content()`.
- **Los votos y las respuestas de evento se descifran al llegar:** se guardan cifrados, como los emite baileys, y además descifrados con la forma del `messages.update` que emite baileys, así `options`, `votes()`, `going` y `attendees()` no descifran en cada lectura; sólo el que no se pudo descifrar al llegar se reintenta al leer, y gana el último voto de cada votante por su hora de envío. La edición de media y el voto propio se publican en `messages.upsert` y se guardan por el mismo camino que cualquier mensaje. `Feed.seen(true)` deja en leído el registro de entrega del estado.
- **Los ajustes del chat —archivar, fijar, silenciar, renombrar, describir, mensajes temporales— se guardan al instante** en la instancia y en el engine en cuanto WhatsApp los acepta, y emiten su evento `chat:*`; el eco que llega después ya no encuentra diferencia y no lo repite. Si el eco no llega, el cambio no se pierde al reiniciar.
- **Estilo del código** alineado con las preferencias del proyecto: sin comentarios dentro de los cuerpos, condiciones afirmativas, privados con `#`.
- **La foto de perfil se guarda en el engine** bajo `/contact/<id>/photo` o `/chat/<id>/photo` con la URL de la que salió y la hora de la consulta: durante 24 horas se lee del engine; después se vuelve a pedir la URL a WhatsApp —el aviso de cambio no llega a todas las cuentas— y el binario sólo se descarga si la foto cambió. Cambiar la foto propia o la del grupo la refresca al instante. `wa.Contact.get` ya no pide la foto al descubrir un contacto.

### Fixed

- **Un documento corrupto o escrito por 8.x ya no rompe un listado.** `Message.list()`, `Feed.list()`, `Feed.create()` sin audiencia y `contact.catalog()` lo omiten, como ya hacían `Chat.list()` y `Contact.list()`; antes lanzaban `SyntaxError` o, con un estado de 8.x, `TypeError`.
- **Una sesión vinculada con 8.x sigue funcionando:** `/session` no cambió de forma y las llaves de app-state que 8.x guardó como texto base64 se recuperan al leerlas.
- **Los app patches ya no hacen que WhatsApp expulse al dispositivo.** Las llaves de app-state se releían como texto base64 y baileys derivaba las claves de mutación del texto: `star`, `archive`, `mute`, `pin` o `markRead` terminaban en `device_removed`.
- **La renovación del PIN reusa el código vigente** en vez de pedir uno nuevo, también tras un reinicio del proceso.
- **Vincular por PIN ya no termina en `Logged out` al vencer la serie de QR.** La librería reconectaba con la identidad provisional que deja `requestPairingCode`, así que baileys iniciaba sesión como el dispositivo principal de la cuenta en vez de registrarse, y WhatsApp respondía 401; ahora una sesión sin `account` —sin vincular— arranca sin esa identidad y, si la serie vence, reconecta al instante.
- **Los decoradores `@every` y `@delay`** se duplicaban en cada `connected` sin `disconnected` de por medio; ahora cada conexión reemplaza los timers de la anterior.
- **`S3Engine`**: `unset` devuelve `true` aunque no haya nada que borrar, y su caché dejaba de ver una escritura cuando la ruta llegaba con y sin `/` inicial.
- **Unir un chat LID a su teléfono** mueve también el binario y la metadata de cada mensaje.
- **`forward()` guarda la copia reenviada** en el chat destino, como cualquier mensaje enviado; antes sólo la tenía quien la recibía.
- **`chats.update` ya no ensucia el documento del chat.** Guardaba dentro una copia del último mensaje —con sus llaves de media—, pisaba el id con el LID —el `id` de un 1:1 salía como LID y `content()` buscaba la biografía en una ficha inexistente— y reemplazaba el contador de no leídos en vez de sumarlo, así que `count` se quedaba en 1. Ahora descarta la copia, guarda el teléfono en `pnJid` y suma el contador como lo define baileys; `count` nunca es negativo.
- **`stopped-typing` y `stopped-recording` salen de la presencia:** baileys reporta el fin de la escritura como `available`, así que nunca se emitían; ahora llega como `online`.
- **`pinned(true)` cuenta los fijados con una sola lectura:** recorría hasta 1000 chats del engine; ahora lee el índice `/pinned`, que mantienen los ecos de WhatsApp (`chats.upsert`, `chats.update`, `chats.delete`, la unión de un LID con su teléfono) y que se arma en la primera conexión si falta.
- **La ficha propia lleva el nombre público de la cuenta**, que baileys guarda en las credenciales y no emite como contacto: en `chat.members()` la cuenta salía con su teléfono por nombre.
- **`baileys` actualizado a `7.2.0`** para confirmar el stanza `<status>` (evita sesiones sordas y `badSession` por acuses) y normalización a `Buffer` de `selectedOptions` en votos descifrados para que `options` y `votes()` coincidan con los hashes de `baileys 7.2.0`.
- **Logs de `libsignal` silenciados** en consola para no volcar `SessionEntry` con llaves privadas del ratchet.

## [8.4.0] - 2026-09-08

### Changed

- **`sync` es `false` por defecto.** Con `true` el primer sync descargaba el historial completo y cada media de ese historial antes del primer `connected`: minutos de descarga y cientos de MB en una cuenta grande, sin que nadie lo hubiera pedido. Ahora el costo lo decide quien lo activa.
- **`RedisEngine.unset()` ya no usa `SCAN`.** Cada borrado recorría el keyspace entero de Redis tres veces, y baileys hace un borrado por cada pre-key que consume. La cascada ahora recorre los índices (`idx:`) y un set nuevo de subdirectorios (`dir:`) y borra por lotes: cuesta el subárbol, no el keyspace. `RedisClient` exige además `sadd`, `srem` y `smembers` (ioredis los trae). Los almacenes escritos antes de 8.4.0 no tienen `dir:`: un `unset` sobre un subárbol viejo deja atrás sus documentos, invisibles para `list`; arranca con un prefijo nuevo o vacía el engine.
- **Los sobres de contenido se desenvuelven como lo hace baileys.** Un chat con mensajes temporales envuelve cada mensaje en `ephemeralMessage`, y la librería lo clasificaba como texto vacío; ahora se desenvuelven los mismos sobres que baileys (`ephemeralMessage`, view-once, documento con caption, edición) antes de clasificar.
- **Los mensajes de sistema dejan de abrir fichas y de reescribirlas.** Un aviso de grupo sin autor caía al JID del grupo y le creaba un contacto; el `pushName` de cada mensaje entrante reescribía la ficha del autor y emitía `contact:updated` aunque nada hubiera cambiado; en grupos el autor por LID no encontraba su ficha y la «descubría» en cada mensaje. Los tres casos quedan: se canoniza el autor, se ignora el JID del grupo y solo se escribe cuando el documento cambia.
- **Menos lecturas por mensaje.** El chat se lee una vez por mensaje entrante y viaja hasta el evento, en vez de tres lecturas del mismo documento.
- **Los índices de orden se persisten al salir de la caché.** `FileSystemEngine` y `S3Engine` difieren la escritura del `.order` un segundo; si el directorio salía de la caché LRU antes, esa escritura se perdía y en S3 el último hijo desaparecía de `list` para siempre. Al expulsar se persiste de inmediato.
- **La cola de escrituras de sesión libera sus entradas.** El mapa de locks crecía una entrada por cada pre-key y sesión Signal escrita y no soltaba ninguna.

### Added

- **Grupos.** `wa.Chat.create(name, members)` y `wa.Chat.join(invite)`; en la instancia `admins()`, `admin()`, `rename()`, `describe()`, `picture()`, `add()`, `remove()`, `promote()`, `demote()`, `invite()`, `revoke()`, `announce()`, `restrict()` y `ephemeral()`. Los cambios llegan como `chat:updated`, `chat:joined`, `chat:left`, `chat:promoted` y `chat:demoted`, con los contactos afectados en el segundo argumento.
- **Envíos.** `sticker()` (WebP estático o animado), `video(…, { gif: true })`, y `mentions` en texto, imagen y video: se escribe `@<teléfono>` y la librería lo traduce al identificador que usa el chat —el LID en los grupos migrados—, así el receptor ve la mención y su `mentioned` es `true`.
- **`Message.pin(value, days?)`** fija o suelta un mensaje por 1, 7 o 30 días; el pin llega como `message:updated` con el nuevo getter `pinned`, en vez de aparecer como un texto vacío.
- **`Product`**, la tarjeta de producto que comparte una cuenta Business: `name`, `description`, `price`, `currency`, `product_id`, `retailer_id`, `url`, `owner`, `thumb()` e `item()`; `type: 'product'`. Solo recepción.
- **`Catalog`**, el catálogo de productos del negocio propio o de cualquier contacto Business: `wa.Catalog.get(uid?)`, `products()`, `product(id)`, `sync()`, `me`; persistido bajo `/catalog/<jid>`. Solo lectura: WhatsApp no respondió la creación de productos desde un dispositivo vinculado.
- **`Contact.business()`**, el perfil Business con descripción, correo, sitios, categoría, dirección y horario; **`Contact.catalog()`**; **`Contact.block(value)`** y **`wa.Contact.blocked()`**. `Account` hereda `business()` y `catalog()`.

### Docs

- La documentación decía cosas que la librería no hacía: `disconnect()` como apagado ordenado (desvincula el dispositivo desde 7.x), `message:reacted` sin el contacto, `Contact` sin `me`, estáticos de `Message` con el cliente como primer argumento, `delete(true)` borrando el documento, `feed:updated` por reacciones, `sync` por defecto en `true`, licencia ISC en el README. Todo eso quedó como es, y `watch()`, `mentioned`, `mentions()`, `Farewell`, `error`, `contact:presence`, `device`, `debug`, `Audio.play()` y `Event.attendees()` aparecen por primera vez en la referencia.

## [8.3.1] - 2026-09-03

### Fixed

- **El índice `/lid` se escribía bajo una clave que nunca se leía.** El LID llega unas veces con sufijo de dispositivo —`233539534610440:76@lid`— y se indexaba tal cual, mientras `jid_of` lo consulta siempre normalizado: todo contacto anunciado con sufijo quedaba irresoluble y volvía como ficha mínima con el LID por nombre. Ahora ambos lados del índice se normalizan al escribirse.
- **`Contact.lid` devuelve el LID sin sufijo de dispositivo**, igual que `jid` ya hacía con el teléfono. Devolverlo crudo impedía casar el identificador con el que el LID aparece en el cuerpo de un mensaje.

## [8.3.0] - 2026-09-03

### Added

- **Menciones en `Message`.** El cuerpo de un texto, una imagen o un video puede mencionar contactos, y ese dato viajaba en el raw sin ninguna forma de leerlo: cada consumidor tenía que abrir `contextInfo` a mano o adivinar por expresión regular. Ahora `mentioned` dice si la cuenta autenticada está mencionada —comparando por JID y por LID, porque se menciona por cualquiera de los dos según el chat— y `mentions()` devuelve los `Contact` mencionados en orden de aparición, con ficha mínima cuando no están persistidos.
- El `caption` conserva el identificador crudo del protocolo (`@233539534610440`), igual que antes: resolver el nombre es responsabilidad de quien presenta el mensaje.

## [8.2.0] - 2026-08-09

### Added

- **Respuestas de asistencia a eventos.** La respuesta «Asistiré / No asistiré / Quizás» llega cifrada (`encEventResponseMessage`) y hasta ahora caía al tipo `text` con contenido vacío: quien escuchaba recibía un mensaje sin cuerpo. Ahora se descifra con el secreto del evento original —el mismo esquema que los votos de poll—, se persiste en el documento del evento (`responses`, una por autor: cambiar de opinión reemplaza, no duplica) y se emite `message:updated` con la instancia `Event` actualizada; nunca aparece como mensaje nuevo en el chat.
- **`Event.going`** — asistentes confirmados, acompañantes incluidos — y **`Event.attendees()`**, las respuestas con el nombre resuelto de cada contacto, en orden de llegada.

## [8.1.0] - 2026-08-07

### Added

- **`message:reacted` ahora dice QUIÉN reaccionó**: el cuarto argumento es el `Contact` autor de la reacción (la instancia `WhatsApp` pasa al quinto). El dato ya se calculaba para persistir la reacción; sólo no viajaba en el evento, y sin él distinguir la reacción real de un usuario del eco de una propia obligaba a cada consumidor a llevar su propio registro de ecos con timeouts. Los handlers existentes no se rompen: ninguno consumía el cuarto argumento posicional.
- **`Contact.me` restaurado**: `true` cuando el contacto es la propia cuenta, comparando por JID y por LID. Existía en la 4.x y la 8.0.0 lo perdió; `members()` sin él no ofrecía forma de apartar la cuenta propia.

## [8.0.0] - 2026-08-05

### Changed

- **BREAKING — `pair()` eliminado.** Pedir el PIN es responsabilidad de `connect()` y tener dos puertas para lo mismo sólo invitaba a usarlas mal. Con QR, el handler recibe cada refresco; con PIN, lo recibe una vez y de nuevo cada vez que caduca.
- **El PIN vuelve a renovarse solo, pero por ciclo propio.** Se pedía uno en cada refresco del QR (~20 s) y cada petición invalida la anterior: el código moría mientras se tecleaba. Ahora se cuenta su ciclo de vida y sólo se renueva al caducar de verdad, gastando un reintento del presupuesto de `reconnect`. Agotado el presupuesto se emite `error` con código `ERR_OTP_EXPIRED`.
- **BREAKING — `Contact.watch()` cambió de firma:** recibe un handler y devuelve la función para dejar de supervisar.

### Added

- **`watch()` en las tres entidades, con el mismo sobre `{ name, payload }`** —`name` dice qué pasó, `payload` trae la instancia ya resuelta—:
  - `Contact.watch()` — entra, sale, escribe, graba, deja de escribir, deja de grabar. Un aviso por acción.
  - `Message.watch()` — en la clase base, así que **todo tipo de mensaje lo hereda**: leído, reproducido (audio) y retirado. Traduce `message:updated`, que no distingue leído de reproducido, a lo que de verdad se quiere saber.
  - `Chat.watch()` — compone los otros dos: lo que hace la persona más los mensajes que llegan. En grupo sólo quedan los mensajes, porque no hay una sola persona a la que seguir.
- **Evento `error`**, para fallos que no tumban la conexión pero que quien la abrió necesita conocer.

## [7.7.0] - 2026-08-05

### Fixed

- **Estados ajenos que nunca aparecían.** El autor se leía sólo de `key.participant` y se guardaba crudo. Cuando WhatsApp identifica a quien publica por LID, ese campo viene vacío —el dato viaja en su alterno— y el estado se descartaba en silencio; si llegaba, quedaba a nombre de un número larguísimo que no casa con ningún contacto. Ahora se acepta el campo alterno y el autor se guarda canónico, como el resto de las identidades.

## [7.6.0] - 2026-08-05

### Added

- **Presencia de contactos: `Contact.watch()` y el evento `contact:presence`.** Dice si alguien entró, salió, escribe o graba. WhatsApp no la difunde por su cuenta —hay que pedirla contacto por contacto— y deja de mandarla al reconectar, así que `watch()` se vuelve a llamar en cada sesión. `paused` no se propaga: es dejar de teclear un instante, no un estado que valga la pena mirar.
- **`WhatsApp.pair()`**: pide otro PIN de vinculación sobre el socket vivo, sin reconectar.

### Fixed

- **El PIN de vinculación dejó de invalidarse solo.** Se pedía en cada refresco del QR —cada ~20 s—, y cada petición caduca la anterior: el código dejaba de servir mientras la persona lo tecleaba, con el síntoma de un PIN correcto que «no lo toma». Ahora se pide una sola vez por conexión; el QR sí sigue renovándose, porque ahí lo que caduca es la imagen.

## [7.5.0] - 2026-08-05

### Added

- **`Audio.played` y `Audio.play()`.** Reproducido es un acuse distinto del de leído —abrir un chat no reproduce nada— y viaja como su propio recibo (`played`), que es lo que enciende el micrófono azul del lado de quien mandó la nota. Sin esto no había forma de acusar una nota de voz ni de saber si la escucharon.

## [7.4.2] - 2026-08-05

### Fixed

- **Abrir un chat ya no tumba la sesión.** `Chat.seen()` marcaba leído con `chatModify({ markRead })`, que emite un *app patch*. Cuando el estado local va por detrás del servidor —lo normal en un dispositivo recién vinculado, que arranca en v0— WhatsApp responde a ese patch expulsando el dispositivo con `conflict (device_removed)`, y el panel lo dispara solo al abrir cualquier chat: la línea moría en el primer chat que alguien mirara, y volvía a morir en cuanto se re-vinculaba. Ahora se acusa con recibos (`readMessages`), que es lo que hacía la 4.5.0 y lo que no toca el estado de la app.

  El rastro en el log es inconfundible: `applying app patch` → `resyncing regular_low from v0` → `synced regular_low to v1` → `device_removed`.

## [7.4.1] - 2026-08-04

### Fixed

- **Las escrituras de la sesión ya no se pisan entre sí.** `creds.update` se persistía sin esperar y `keys.set` disparaba todas sus claves en paralelo, así que dos escrituras sobre el mismo archivo podían resolverse en orden inverso y dejar el estado viejo encima del nuevo. El `tmp+rename` del engine garantiza un archivo íntegro, no el último: unas credenciales bien formadas pero atrasadas no se notan en disco y WhatsApp las rechaza en el handshake, cerrando la sesión. La referencia oficial de baileys (`useMultiFileAuthState`) toma un mutex por archivo exactamente por esto. Ahora cada ruta de `/session` tiene su cola.
- **El borrado por `loggedOut` espera a las escrituras en vuelo.** Sin eso una de ellas aterrizaba después del `clear()` y resucitaba las credenciales, dejando que la siguiente conexión arrancara sobre los restos de una sesión ya muerta.

### Added

- **El evento `disconnected` ahora dice por qué**, con un segundo argumento `Farewell` (`code`, `reason`, `expired`, `detail`). Antes un cierre remoto era indistinguible de otro: el evento sólo avisaba que se cerró, el logger va en silencio y `autoclean` borra la evidencia antes de que nadie pueda mirarla. Con esto un cierre queda como `loggedOut (401) · Stream Errored (conflict)` y se puede diagnosticar.

## [7.3.1] - 2026-08-04

### Changed

- **El nombre por defecto de la sesión vuelve a ser `Chrome` en `Windows`.** La librería traía `Orchestrator`, que es el nombre de un proyecto que la consume: un valor por defecto no puede arrastrar la identidad de quien la usa. Nombrar la sesión sigue disponible con `device` y es decisión de quien la inicializa.

## [7.2.0] - 2026-08-04

### Changed

- **`disconnect()` cierra la sesión de verdad: desvincula el dispositivo del teléfono.** Antes sólo colgaba el socket, así que para WhatsApp el dispositivo seguía vinculado y seguía ocupando uno de los **cuatro** cupos de la cuenta. Las sesiones abandonadas —contenedor eliminado, archivos borrados— quedaban como fantasmas permanentes, y al agotarse los cupos WhatsApp empezaba a expulsar las sesiones más antiguas de esa cuenta, **incluida la propia `web.whatsapp.com` de la persona**. La promesa ya no resuelve hasta que el teléfono acusó la desvinculación.
- **Los flags de `disconnect()` modulan efectos secundarios, no si la sesión muere.** `silent` sólo calla el evento `disconnected` local; `destroy` decide si el engine se vacía o conserva chats, mensajes y contactos para estudiarlos. Las credenciales se borran en los dos casos: el dispositivo ya no existe y reconectar con ellas sólo devolvería un `loggedOut`.

### Added

- **Opción `device`: el nombre con el que la sesión aparece en «Dispositivos vinculados» del teléfono.** Todas se anunciaban como `Chrome (Windows)`, indistinguibles entre sí e indistinguibles de un navegador real, así que una cuenta con varias no ofrecía forma de saber cuál cerrar. El valor por defecto sigue siendo `Chrome` en `Windows`: nombrar la sesión es decisión de quien la abre.

### Fixed

- **El mismo contacto ya no aparece dos veces, una de ellas como un número larguísimo.** El índice que traduce LID a teléfono se guardaba apuntando a sí mismo (`/lid/1409…@lid → "1409…@lid"`), y como eso es un valor válido cortaba la cadena de respaldos justo antes del mapping de baileys —el único que sí conocía el teléfono—. El contacto quedaba partido en dos fichas y dos chats que nunca se reencontraban, y el que llevaba el LID se mostraba sin nombre. Ahora el teléfono es la identidad con la que se guarda a alguien, y al conectar se une lo que quedó partido en sesiones anteriores.
- **El nombre de la propia cuenta.** Se leía sólo del login, que en una reconexión no lo trae, y cuando sí lo traía llegaba enmascarado (`+58∙∙∙∙∙∙∙∙40`) y tapaba al verdadero. Ahora una máscara no se acepta como nombre —ni para la cuenta ni para un contacto— y el nombre se busca también en la ficha propia guardada por LID.
- **El nombre con el que la línea se anuncia** se descartaba: sólo se leía de los mensajes ajenos, y los propios —que son justamente los que lo llevan— se ignoraban.

### Nota de migración

Quien llamara a `disconnect()` esperando sólo colgar el socket (por ejemplo al apagar un proceso) **debe dejar de llamarlo**: el socket muere con el proceso y las credenciales sobreviven para reconectar. `disconnect()` es ahora una operación deliberada y definitiva.

## [7.1.0] - 2026-08-03

### Changed

- **A revoked message is flagged, not erased.** When someone deletes a message for everyone — the peer, another of your devices, or `msg.delete(true)` from this client — the document stays in the engine with `revoked_at` set instead of being unset, and `message:deleted` carries it. Interfaces can now show "this message was deleted" where the message was, like WhatsApp does, instead of a hole in the history. `msg.delete(false)` (delete for me) still removes it locally, which is what that action means.
- **The revoke notice is matched across addressings.** The protocol notice may arrive LID-addressed while the document lives under the JID (or the other way around): the lookup now tries the chat named by the protocol and the one of the envelope, so revocations no longer slip through unmatched.

### Added

- **`Message.revoked` and `Message.revoked_at`.** Boolean and ISO date of the revocation; the document persists `revoked_at` and keeps it across the rewrites of later upserts.

### Fixed

- **View-once now actually arrives.** Sending with `once` produced a message WhatsApp acked and never delivered: baileys wraps the content in `viewOnceMessage`/`viewOnceMessageV2`, and a wrapped view-once stalls at "sent" forever. The proto WhatsApp itself delivers carries the media **flat**, with `viewOnce` set on the media node and `isViewOnce` on the key — that is what this version relays, and the recipient receives it as a real one-time photo, video or audio. Verified against the proto of an incoming view-once and confirmed on the receiving phone.
- **`Message.once` recognises every form of the flag.** It used to look only for the legacy wrappers, so a view-once sent by a current client read as a normal message. It now also reads `key.isViewOnce` and the media's own `viewOnce`.

### Known limitation

- **A received view-once cannot be downloaded from a companion session.** WhatsApp delivers view-once content only to the primary phone: a linked client (this library, WhatsApp Web) gets the envelope flagged `isViewOnce` and, at best, the media metadata **without `url`, `mediaKey` or `directPath`** — the fields needed to fetch it. So `Message.once` is true and the message can be listed, but its binary is not obtainable. This is by design on WhatsApp's side, not a limitation of the code.

## [7.0.1] - 2026-08-02

### Fixed

- **Messages died at a single check when the receiver asked for a retry.** When the peer cannot decrypt a message (session desync — routine against WhatsApp Business API numbers, which rotate keys often) it sends a retry request. The internal baileys retry cache indexes the sent message by its JID, but the retry request arrives addressed by LID, so the lookup missed, baileys answered "message not available" and the message was silently lost forever — stuck at one check while the very next message, encrypted over the renegotiated session, went through. That alternating loss is fixed by wiring the official `getMessage` fallback to the engine: the store locates the message under either addressing and baileys re-encrypts and resends it.

## [7.0.0] - 2026-08-01

### BREAKING CHANGES

- **The client is the emitter and the session; everything else moved into `connect`.** `WhatsApp` exposes `emit/on/once/off`, `connect`, `disconnect`, `engine` and the entities it publishes once the socket exists: `wa.Contact`, `wa.Chat`, `wa.Message` and `wa.account()`. Before the first `connect` those properties are undefined. Event processing lives inside `connect` as listeners over the socket — no private methods, no handler modules, no internal channel.
- **Entity factories take the live session.** `contact(init)`, `chat(init)`, `message(init)` and `Feed` receive `{ wa, engine, socket }`, so their methods no longer null-check the socket. Each entity file exports its base class as `default` plus its factory; the package barrel keeps every public name (`Contact`, `Chat`, `Message`, `Feed`, subclasses, engines).
- **`Message` statics dropped the client argument.** `Message.text(wa, cid, …)` is now `wa.Message.text(cid, …)` — same for `get`, `list`, every send and every by-id action. The `message(wa, raw)` factory is gone: `new Message(init, raw)` derives the document from a raw `WAMessage` and returns the per-type subclass from the constructor itself (`new Message(init, poll_raw) instanceof Poll`).
- **`wa.profile()`, `wa.feed()` and the `wa.contact` getter were replaced by `Account`.** `await wa.account()` returns an `Account extends Contact` bound to the session.
- **`internal.ts` removed.** The socket no longer travels through a WeakMap: entities receive it in their `init`. The shared identifier resolution is now `jid_of(engine, uid, socket?)`, exported from the store barrel.
- **`IWhatsApp`, `DisconnectOptions` and `ReconnectOption` are derived types.** The client file exports only the class; the entry point derives those names from it, so existing imports keep compiling.

### Added

- **`Account extends Contact`** — the authenticated account: `rename(name)` updates the public name, `picture(content)` sets the profile picture (Buffer or URL; `null` removes it), `content()` reads the bio and `content(text)` updates it, `online(value)` publishes presence (the socket starts with `markOnlineOnConnect: false`), and `post({ caption, buffer, audience })` publishes a status where the audience accepts `Contact` instances, JIDs, LIDs or phone numbers.
- **`connect` over a live session replaces it** — the previous socket is closed silently before opening the new one.

### Fixed

- **`Feed.content()` read a path that never existed** (`/chat/status@broadcast/message/…` instead of `/status/…`), so status binaries were never found. `Feed` now overrides `content()` with the real path.
- **A module cycle crashed direct imports.** `message → contact → status → message` left `Feed extends Message` evaluating against an uninitialized binding when the message module was the entry point. Moving `jid_of` to the store barrel broke the cycle; every module now loads standalone.
- **Factory return types exposed the bare base.** `Chat.get`/`list` (and Contact's) typed their result as the base class without methods, so consumers lost `chat.pin`, `chat.messages` and friends at compile time. The factories now name their class (`_Chat`, `_Contact`) and the event map types instances of the bound classes.

## [6.2.3] - 2026-08-01

### Changed

- **The client file is down to the class alone.** Inline comments are gone and the JSDoc is one bilingual line per member plus its `@param`/`@returns`/`@throws`; `sniff_media`, `write_content` and the poll-vote decryption dissolved into the two places that used them, and so did the type tables and the numeric status constants, which now read from `proto.WebMessageInfo.Status`. The module no longer exports anything but `export default class WhatsApp`: `IWhatsApp`, `DisconnectOptions` and `ReconnectOption` are derived in the entry point from the class itself, so the package's public surface is unchanged. 897 lines against 1214.
- **The internal channel only carries the socket.** `bind(owner, socket)` and `session(owner)` replace the state object with a function inside, and `resolve_jid` became a plain function in `internal.ts` that takes the owner. The constructor's wiring is now `bind(this, null)`.

## [6.2.2] - 2026-08-01

### Changed

- **The event processing moved into `connect` and shrank.** 6.2.1 had relocated the handlers to a `lib/handlers.ts` without actually removing anything: the client plus that file added up to more lines than the original. They now live inside `connect` as local closures sharing four helpers (`load`, `save`, `fire`, `locate`), which removed 14 exported signatures with their bilingual JSDoc; the contact merge became a single spread, the chat flags compute their patch and their event in one place instead of two, poll-vote decryption became a dedicated function, and message bodies are a table by type. The module is a single file again: 1214 lines against the 1511 it started with. **The public API is unchanged**, verified by diffing the emitted declarations.

## [6.2.1] - 2026-08-01

### Changed

- **`connect` wires the socket and the class stops holding the processing.** Every baileys handler (`messaging-history.set`, contacts, LID mapping, chats, messages and receipts) is now a plain function in `whatsapp/lib/handlers.ts` that takes the client, processes the event and re-emits it through `wa.emit(...)`; `connect` subscribes them and owns the serial chain that keeps two events over the same document from interleaving. The client dropped its 17 private methods and went from 13 private fields to 3 — the emitter, the normalized options and the teardown that `disconnect` invokes — while connection state (retries, timer, intentional/silent close) lives in the closure of the connection that owns it. `index.ts` went from 1511 lines to 671. **The public API is unchanged**: same options, same properties, same methods, same events, verified by diffing the emitted declarations against 6.2.0.

## [6.2.0] - 2026-07-31

### Added

- **`activity` on the chat document** — epoch ms of the chat's last message. It is now the score every chat write passes to the engine, so `Chat.list` comes back ordered by real activity instead of by whichever document happened to be written last. The field is additive: a document stored without it falls back to the last persisted message, so no migration is required.

### Fixed

- **Any chat write reordered the list.** Chats were persisted with no score, and `Engine.set` defaults to `Date.now()`, so pinning, archiving, muting, marking as read or merely receiving a flag update pushed the chat to the top of `Chat.list`. This is the same defect already fixed for messages in 6.0.0. Every chat write — the sync upserts, the flag updates and the `pin`/`archive`/`mute`/`seen` actions — now passes the chat's activity, and only a new message moves it.

## [6.1.3] - 2026-07-31

### Fixed

- **Completing a contact card emitted no event.** `#persist_contact` only announced `contact:created`, and only when the card did not exist. A card that existed blank and then got its name (the usual case after a re-sync, or when a message arrives carrying a `pushName`) changed on disk in silence, so any consumer memoizing contacts kept showing the bare phone number until it restarted. It now emits `contact:updated` whenever the merge actually changes a field.

## [6.1.2] - 2026-07-31

### Fixed

- **Re-syncs wiped contact names.** `contacts.upsert` arrives during a re-sync with the fields empty, and `#persist_contact` overwrote the whole document with it, so `name`, `notify` and `verified_name` already known were lost and chats fell back to showing the bare phone number (a verified business that read `Cleverty` turned into `56927587725`). The document is now merged: an incoming `null` never erases a value already stored. `contacts.update` also picks up `verifiedName`, which it was ignoring.
- **A blanked contact card now heals itself.** Message upserts filled the contact in only when it did not exist; they now also complete it when it exists with no name at all, using the `pushName` and the verified business name that travel with the message.

## [6.1.1] - 2026-07-31

### Fixed

- **Message state could move backwards.** WhatsApp re-emits acks out of order when a session reconnects — a `sent` (2) arriving after a `delivered` (3) for the same message — and `messages.update` applied whatever came last, so a message already read fell back to sent and the UI showed fewer ticks than it had. The state now only moves forward; `error` stays terminal and may still override. The history re-sync got the same guard: when a document is rewritten because something else changed (an edit, a star), the state already known is kept instead of the one the history reports.

## [6.1.0] - 2026-07-31

### Fixed

- **Message state never advanced on LID-addressed chats.** `messages.update`, `message-receipt.update` and reactions looked the document up at `/chat/${key.remoteJid}/message/${key.id}`, but WhatsApp addresses those updates by LID —with a device suffix (`…:9@lid`) more often than not— while the document lives under the JID it was stored with. Every receipt was silently dropped and messages stayed in `pending` forever. The three handlers now resolve the chat before reading, and `#resolve_jid` normalizes the device suffix out of a LID.
- **Quoted messages were sent without the quote.** `send()` passed `quoted` inside `sendMessage`'s *content*, but baileys reads it from the *options* argument, so the outgoing message carried no `contextInfo` and `mid` came back `null`. This affected **every reply**: the `mid` option of the statics *and* all the instance reply methods (`msg.text()`, `msg.image()`, `msg.video()`, `msg.audio()`, …), which always quote the message they hang off. The quote now travels in the options and works for every message type.

### Added

- **`Message.reason`** — why the server rejected a message when `status` is `error`: `restricted` (code 463: WhatsApp limited the account and blocks opening new chats, existing ones keep working), `invalid-session` (479), or the raw code for anything else. `null` in any other state. The rejection stub is now persisted with the message.
- **`Message.business`** — verified business name signing the message (what WhatsApp renders under the text of a Business account), or `null`.

## [6.0.0] - 2026-07-31

> Publicada como `5.1.0` por error de numeración y deprecada acto seguido: los cambios de
> abajo son breaking, así que la versión correcta es la 6.0.0.
> Released as `5.1.0` by a numbering mistake and deprecated right after: the changes below are
> breaking, so the correct version is 6.0.0.

### BREAKING CHANGES

- **Entities rewritten to a minimal surface.** `Contact`, `Chat`, `Message` and `Feed` now expose only their documented properties and methods; every entity file exports just its base class and its factory. Removed along the way: `IContactRaw`/`IChatRaw`/`IMessage`/`MessageStatus` and the `Send*` types (the shapes are inline and reused via indexed access, e.g. `Message['_raw']`), the `contact_name` helper, `Contact.rename/refresh/me/content/id`, `Chat.cid/content/read/readonly/refresh`, `Message.watch/count` and the `Gps` class (now `Location`).
- **`Message` subclasses are module-level exports** — `Text`, `Image`, `Video`, `Audio`, `Sticker`, `Document`, `Location`, `Poll`, `VCard`, `Event` extend `Message` and are imported directly (`msg instanceof Poll`) instead of hanging off the client (`wa.Message.Poll`). Instances are built with `message(wa, raw)`, which accepts the persisted document or a raw `WAMessage` and dispatches by type; `Message` statics take the client first (`Message.text(wa, cid, …)`).
- **Readable message values** — `status` is now `'error' | 'pending' | 'sent' | 'delivered' | 'read' | 'played'`, `created_at` and `expires_at` are ISO UTC strings, `delete()` defaults to this-device-only (`delete(true)` deletes for everyone), and `mime` reports `text/json` for poll/location/vcard/event. The persisted document keeps the protocol numeric values, so no data migration is required.
- **`Feed` extends `Message`** — inherits `author/chat/content/stream`, adds `viewed`/`view()`, and throws `ERR_FEED_UNSUPPORTED` on everything a status cannot do (`react`, `star`, `edit`, `forward`, `delete`, replies).
- **The client's internal state is now truly private.** `_socket`, `_event`, `_resolve_jid`, `_phone`, `_method`, `_autoclean`, `_reconnect` and `_sync` became JS `#` fields: they no longer show up in `Object.keys`, `getOwnPropertyNames` or symbols, and the `.d.ts` only emits `#private`. Consumers interact through `on`/`once`/`off`/`emit` and the documented methods; entities reach the socket via an internal friend channel that is not part of the public barrel. Code reaching into `wa._socket` for raw baileys access must be reworked.
- **Linking method simplified** — without `phone` the method is always QR; `method` only picks the channel when `phone` is set (OTP by default). Previously `method: 'otp'` without a phone silently fell back to QR.

### Added

- **Ordering score in the `Engine` contract** — `set(path, value, score?)`: the score (document epoch ms, e.g. `created_at`) drives `list` ordering instead of write time. `FileSystemEngine` applies it via file mtime, `RedisEngine` via the sorted-set score and `S3Engine` via its persisted index. Every message write passes `created_at`, so re-syncs that rewrite history no longer destroy chronology.
- **Persisted reactions** — reactions live on the message document and survive restarts; `msg.reactions()` returns `{ emoji, count }[]`.
- **Media metadata straight from the protocol** — `Image`/`Video` expose `width`, `height`, `size` and `thumb()`; `Video`/`Audio` expose `duration`; `Audio` adds the protocol `waveform` (0-100, ready to paint without decoding the file); `Text.preview()` returns the embedded link card (`{ link, name, content, thumb }`).
- **Optional binary operations in the `Engine` contract** — `get_buffer?` / `set_buffer?` store media raw instead of base64 inside JSON (33% less weight and no parsing to read it back), implemented by `FileSystemEngine` (a `content.bin` next to the document), `RedisEngine` (its own key, via `getBuffer`) and `SQLiteEngine` (a `BLOB` column). Both are optional: a driver without them stays valid and the library falls back to the serialized document, which is also how already-stored sessions keep working with no migration.
- **`Sticker` message type**, `msg.message()` for the quoted message, real view-once detection in `msg.once`, and `once` as a send option.
- **`wa.profile({ name, content, photo })`** — updates the WhatsApp profile in one call: public name, bio and picture (URL or Buffer; `null` removes it). Throws `ERR_PROFILE_PICTURE_LIB` when neither `sharp` nor `jimp` is installed, since baileys needs one of them to resize the picture.
- **`wa.feed({ content, caption, contacts })`** — publishes a status broadcast and returns the created `Feed`. `contacts` is the audience: WhatsApp does not deliver the status to anyone outside `statusJidList`. Text (caption only) or image/video (type inferred from the binary signature).
- **`wa.contact`** — the authenticated account as a `Contact` (jid, lid, name), or `null` while there is no session.
- **`wa.emit(event, …)`** — public emitter, so entities and consumers propagate events through the same documented surface.
- **`SQLiteEngine`** — SQLite persistence driver: one `(path, parent, score, value)` table with a `(parent, score DESC)` index. The most efficient built-in driver, since it delegates to the engine what the others hand-roll: `list` is an indexed `ORDER BY score DESC LIMIT/OFFSET` (no in-memory index, no order file), `count` a `COUNT(*)` and cascading `unset` a single range statement. Measured on a real 55,146-message chat against the filesystem: **220 MB → 64 MB on disk**, first `list` **115 ms → 0.6 ms**, writes 0.34 ms → 0.19 ms, and two files instead of ~110,000 inodes. Adds no dependency: the already-open database is injected (`new SQLiteEngine(db)`) and both `better-sqlite3` and the native `node:sqlite` satisfy the `SQLiteDatabase` interface.
- **`S3Engine`** — AWS S3 persistence driver implementing the `Engine` contract, with an optional in-memory cache. Options: `{ s3, bucket, basedir, cache }`, where `cache` is `false` (disabled) or `{ ttl, when(key) }` — `when` decides which keys are cached and each entry is cleared by a `setTimeout` (no read-time expiry check). Requires the peer `@aws-sdk/client-s3`.

- **`Document.name` and `Document.pages`**, `Chat.count` (unread messages) and `Chat.content()` — the group's subject or, on a 1:1, the contact's bio; async because neither lives in the chat document.

### Fixed

- **`@from()` was broken by the client encapsulation** — it reached `wa._resolve_jid` through a cast that hid the type error, so the guard threw at runtime. It now goes through the internal channel.
- **Re-syncs no longer rewrite nor re-download the already-persisted history.** On every reconnect baileys re-delivers the full history; documents without visible changes are now skipped entirely (no write, no event spam) and message binaries are only materialized on first delivery — previously every reconnect rewrote every doc and re-downloaded every media file.
- **Atomic writes in `FileSystemEngine`** — documents are written to a temp file and renamed, so an interrupted write can no longer leave a truncated `index.json`.
- **Corrupt documents no longer poison reads** — `deserialize` returns `null` on invalid JSON instead of throwing, so one truncated doc behaves as missing instead of breaking the whole page.
- **Duplicate handler wiring on reconnect** — calling `WhatsAppBot.connect()` again (e.g. after a manual `disconnect`) re-wired every decorated handler, firing each one twice per event. Wiring now happens once per instance.
- **Serialized event handling** — baileys handlers ran concurrently and interleaved read-modify-write cycles over the same document (lost updates). All business handlers now run through a per-client serial queue.
- **Read receipts persist message status** — `message-receipt.update` now advances `status` to `READ`/`PLAYED` on the stored document (it previously only emitted `message:seen`, leaving the doc stale).
- **`connect()` while connected self-heals** — an existing socket is closed silently before starting the new one instead of leaking two live sockets.
- **`disconnect({ silent: true })` finally works** — the option was dead code (`void options.silent`); it now actually suppresses that close's `disconnected` event.
- **`wa.Message` works again after the entity refactor** — it is a bound-shortcut object exposing the same `Message` statics without repeating the client, plus the ten subclasses for `instanceof`.

### Changed

- **baileys upgraded to `7.0.0-rc14`** — brings the profile-picture `tctoken` fix (rc13 nested it wrong in the IQ, so `profilePictureUrl` could hang for contacts with a privacy token), a refreshed WhatsApp Web version and the experimental `Browsers.android`.
- **Every engine now keeps a per-directory sorted index, maintained incrementally.** `list` and `count` no longer scan and re-sort the parent on each page — the ordering is kept up to date by `set`/`unset`. Measured on a real 55.146-message chat: **warm page 21 ms → 1.3 ms**, `count` O(1), index memory ~7 MB and bounded (LRU, `cached` option, default 12 directories).
  - `FileSystemEngine` — index backed by `<dir>/.order`, so a fresh process no longer needs 55k `stat` calls: **cold page 728 ms → 115 ms**. The file is rebuilt automatically when the child count does not match (external deletions) or when it is unreadable.
  - `RedisEngine` — the index already lived in Redis; writes now group document and index in a **pipeline**, halving latency and removing the window where a crash between `SET` and `ZADD` left a document orphaned from the index (invisible to `list`).
  - `S3Engine` — used to page by listing the **whole** prefix on every call (~55 `ListObjectsV2` per page on a large chat); it now lists once and reuses the index, backed by the `.order` object. That object also stores the explicit `score`, which S3 cannot represent (`LastModified` is read-only), so **`S3Engine` finally honors chronological ordering** like the other drivers.
- **Shared driver utilities moved to `store/engine/lib`** (`SortedIndex`, `IndexCache`, path helpers). `FileSystemEngine` and `RedisEngine` no longer reach the barrel that re-exports `S3Engine`, so importing them never pulls the optional `@aws-sdk/client-s3` peer.


### Changed (internal)

- **Internal refactors with no public API or behavior changes.** Deduplicated the contact upsert logic into a private helper shared by `contacts.upsert` and the message auto-create path; consolidated the bot decorator schema initialization into `ensure_schema` (now reused by `resolve` and `register_workflow_step`, with `once`/`command` composing over `resolve`).
- **Parallelized independent I/O in the Signal session store** — `keys.get` / `keys.set` now use `Promise.all` instead of serial `await` loops, reducing handshake latency.
- **Declarative cleanups** — contact-update patch built with conditional spread; engine `list` filters with `.filter()` instead of imperative push loops.

---

## [4.2.0] - 2026-06-16

### BREAKING CHANGES

- **`Contact.chat` is now an async method** — `chat(): Promise<Chat>` instead of an eager sync property, for consistency with `Message.chat()` / `Message.author()`. Call sites must switch from `contact.chat` to `(await contact.chat())`.
- **Removed the `contact:deleted` event** — baileys never emits `contacts.delete`, so the event and its dead listener were removed from `WhatsAppEventMap`.

### Changed

- **baileys upgraded to `7.0.0-rc13`** — `shouldSyncHistoryMessage` is now set explicitly to preserve the rc.9 history-sync behavior (rc13 changed its default); removed the deprecated `printQRInTerminal`; `disconnect()` now awaits the async `socket.end()`.

### Added

- **`Document` entity** (`documentMessage`) — files sent as documents (PDF, image, audio, video, etc.), with `file_name`, `size`, `pages`, `title` getters and `wa.Message.document(cid, buf, { file_name, mimetype?, caption? })`.
- **`VCard` entity** (`contactMessage` / `contactsArrayMessage`) — contact cards with a `contacts: { name, phone }[]` getter and `wa.Message.vcard(cid, [{ name, phone }])` (the vCard is generated with a clickable `waid`).
- **`Event` entity** (`eventMessage`) — calendar events with `name`, `start`, `end`, `canceled`, `link`, `place` getters (description via the inherited `caption`) and `wa.Message.event(cid, { name, caption?, start, end?, place? })`.

---

## [3.1.1] - 2026-05-18

### Fixes

- **Poll vote encryption**: `Poll.select()` now derives the HMAC with the normalized LID identity (`socket.user.lid` stripped of device suffix) for both voter and creator JIDs. WhatsApp silently dropped votes whose HMAC used the phone JID. Mirrors the fix `devmsh/whatsapp-bridge` applies to whatsmeow.
- **`messageSecret` base64 normalization**: `Poll.select()` decodes `messageContextInfo.messageSecret` from base64 string when needed (proto deserialization may produce string instead of `Buffer`), avoiding a wrong HMAC key.
- **Orchestrator `pollUpdateMessage` decrypt**: aligned to the same LID-normalized identity. Previously self-vote echoes silently failed `decryptPollVote` because the voter JID was taken from `msg.key.remoteJid` (counterpart) instead of our own LID.
- **Local merge after `Poll.select()`**: `socket.relayMessage` does not emit a local upsert to the originating companion, so the bot's own vote never came back through `messages.upsert`. `Poll.select()` now merges the vote into `_doc.raw.pollUpdates` and emits `message:updated` directly so `options[].count` reflects the change without waiting for a non-existent echo.

### Features

- **`SendPollOptions` export**: new public type extending `SendOptions` with `multiple?: boolean`. `wa.Message.poll(cid, p, { multiple: true })` and `msg.poll(p, { multiple: true })` now accept the flag. Internally maps to baileys' `selectableCount` (`1` → single via V3 proto, `0` → multi via V1 proto).
- **`IMessage.multiple` persisted flag**: `wa.Message.poll()` writes the explicit `multiple` to the persisted doc. `Poll.multiple` reads this flag first because WhatsApp normalizes `selectableOptionsCount` to `0` on echo of own polls regardless of intent. Foreign polls keep falling back to the proto count.

---

## [3.1.0] - 2026-05-18

### BREAKING

- **`status@broadcast` messages no longer emit `message:*`**: publications, edits, reactions and revocations on status broadcasts are routed to the new `feed:*` event channel. Consumers that filtered statuses inside `message:created` handlers must migrate to the dedicated `feed:*` listeners.
- **`status@broadcast` no longer emits `chat:*`**: `chats.update` entries with `id === 'status@broadcast'` are silenced. Previously the orchestrator persisted a virtual `/chat/status@broadcast` and emitted `chat:archived`/`chat:muted`/`chat:pinned` against it.
- **Storage layout**: status documents live at `/status/{id}` (was `/chat/status@broadcast/message/{id}`). Pre-existing status entries become orphaned (expire naturally within 24h).

### Features

- **`Feed` entity** (`src/lib/status`): represents a status broadcast post. Exposes `id`, `type`, `viewed`, `caption`, `created_at`, `expires_at`, plus `author()`, `stream()`, `content()` and `view()`. The 24h TTL is exported as `FEED_TTL_MS`.
- **New events**: `feed:created` (publication), `feed:updated` (reaction via `messages.reaction` or read receipt via `message-receipt.update` or `Feed.view()` call), `feed:deleted` (`protocolMessage` REVOKE).
- **Public exports**: `Feed`, `FEED_TTL_MS`, `IFeedRaw`, `FeedType` from `@arcaelas/whatsapp`.

### Performance

- **`Message.author()`** and **`Message.chat()`**: instance-memoized via promise cache (`??=`). First call hits the engine; subsequent calls reuse the same resolved promise — race-free under concurrent access.
- **`Feed.author()`**: harmonized to the same promise-memoized pattern.
- **`Chat.members()`** (groups only): the underlying `groupMetadata` response is memoized on the instance with a 15s TTL. Concurrent calls within the window share a single socket round-trip.

### Internal

- `WhatsApp._event` exposed as `@internal readonly` (was `private`) so entities in sibling modules can emit (e.g. `Feed.view()` emits `feed:updated`).

---

## [3.0.2] - 2026-04-30

### Features

- **`Message.mime`**: synchronous getter exposed on the base `Message` class (returns `_doc.mime`). Previously the field was only accessible on the internal document.
- **`Message.stream()`**: instance method moved to the base class so any `Message` typed reference can call it (was only defined on `Image`/`Video`/`Audio`). Returns a `Readable` of the media bytes (cache → baileys download → empty buffer fallback). The subclasses now inherit it directly.

### Internal

- Removed redundant `stream()` overrides on `Image`, `Video`, `Audio`. Their `content()` overrides remain (they drain the inherited stream).

---

## [3.0.1] - 2026-04-30

### Fixes

- **Build**: `build:esm` now passes `--resolve-full-paths` to `tsc-alias` so emitted ESM imports include explicit `.js` extensions and `/index.js` for directory imports. Without this, Node.js raised `ERR_UNSUPPORTED_DIR_IMPORT` when consumers loaded the package (`@arcaelas/whatsapp` and `@arcaelas/whatsapp/decorators`). Republished 3.0.0 was unpublished and superseded by 3.0.1.

---

## [3.0.0] - 2026-04-21

### BREAKING

- **Package layout**: public entry points split into core (`@arcaelas/whatsapp`) and decorator API (`@arcaelas/whatsapp/decorators`). `exports` map added to `package.json`.
- **Engine classes renamed**: `Redis` → `RedisEngine`, `FileSystem` → `FileSystemEngine`. Importing the old names breaks.
- **Source tree restructured**: V1 root files (`src/Chat.ts`, `Contact.ts`, `Message.ts`, `WhatsApp.ts`, `src/store/*`) removed; all library code now lives under `src/lib/{chat,contact,message,store,whatsapp,bot}/`.
- **Event signatures extended**: `message:*` and `contact:*` listeners now receive `[entity, chat, wa]` (was `[entity, wa]`). `message:reacted` is `[msg, chat, emoji, wa]`.
- **Previously public internals made internal**: `wa.socket` getter removed; `wa.resolve_jid()` renamed to `wa._resolve_jid()` (internal use only). Consumers should use the public delegates `wa.Message`, `wa.Chat`, `wa.Contact`.
- **Message base class**: single-class architecture with specialized subclasses (`Text`, `Image`, `Video`, `Audio`, `Gps`, `Poll`). Constructor is `new Message({ wa, doc })`.
- **Engine contract is string-only**: `Engine.{get,set,unset,list,count,clear}` operate on strings; serialization via `BufferJSON` moved to a dedicated layer (`serialize`/`deserialize`).
- **`disconnect()` emits a Boom-like error with `statusCode=428`** (`connectionClosed`) so the close handler sees an explicit signal instead of `undefined`.

### Features

- **`@Bot(options)` class decorator**: turns any class into a WhatsApp bot with default options; constructor accepts a partial override.
- **Method decorators**: `@on(event)`, `@guard(pred)`, `@once([event])`, `@command(pattern)`, `@from(phone|jid|lid|array|pred)`, `@pair()`, `@pipe(workflow, index)`, `@every(ms)`, `@connect()`, `@disconnect()`.
- **`WhatsAppBot`**: optional base class that wires decorated handlers at `connect()`.
- **Workflow pipelines**: `@pipe(name, index)` executes multiple steps sequentially on `message:created`, sharing the same mutable arguments between steps.
- **`@pair()` runs in parallel**: multiple methods decorated with `@pair` run concurrently via `Promise.all` when baileys emits a code.
- **Auto-register to `message:created`**: methods decorated with `@guard` or `@from` without an explicit `@on` register implicitly to `message:created`.
- **`@once(event)` shortcut**: combines `@on(event) + @once()` in a single decorator.
- **Client options**:
  - `autoclean` (default `true`): on remote `loggedOut`, clears the entire engine. With `false`, only `/session/creds` is removed, preserving history.
  - `reconnect` (default `true`, infinite with 60s interval): accepts `boolean`, `number` (max attempts), or `{ max, interval }`. Transient closes (`restartRequired`) do not consume retry budget.
  - `sync` (default `false`): enables baileys `syncFullHistory`; a new `messaging-history.set` handler persists imported chats/contacts/messages.
- **PIN refresh**: every baileys QR refresh emits a new pair code via the callback (previously emitted only once per `connect()`).
- **Re-read of creds on each retry**: the internal `start()` re-reads `/session/creds` before each attempt so external cleanups take effect on reconnect.
- **Message getters**: `msg.type`, `msg.from` exposed as synchronous getters.

### Fixes

- **`restartRequired` (515) treated as transient**: the baileys post-pair-success reset no longer emits `disconnected` and reconnects with zero delay.
- **Retry timer cancellation**: `disconnect()` cancels any pending reconnect `setTimeout`, eliminating ghost reconnections.
- **Engine cleanup order**: on `loggedOut`, the engine cleanup (`clear()` or `unset('/session/creds')`) completes before `disconnected` is emitted, so listeners see the final state.

### Internal

- Stage 3 decorator infrastructure with `Symbol.metadata` polyfill for Node < 22.
- `tsconfig.json`: removed `experimentalDecorators` and `emitDecoratorMetadata` (required by Stage 3).
- JSDoc bilingüe (Spanish + English) across the public surface.
- Clean-code pass on the decorator layer: no early returns, no inline comments inside functions, consistent `snake_case` for method names.

### Documentation

- Rewrite all English references (`whatsapp`, `chat`, `contact`, `message`, `engines`, `events`, `schema`) against the V3 source.
- Rewrite all English examples (`basic-bot`, `command-bot`, `custom-engine`, `media`, `groups`, `polls`) with runnable V3 snippets using the required `engine` option, `connect(callback)` flow and `(msg, chat, wa)` event signatures.
- Rewrite home (`index`, `installation`, `getting-started`) and advanced (`engine`) docs to match the V3 API surface.
- Add `references/decorators.md` documenting the full Stage 3 decorator API with stacking rules.
- Add `examples/decorator-bot.md` with a complete runnable bot that uses every decorator.
- Translate all 19 EN docs to Spanish at the corresponding `.es.md` paths.
- Remove `baileys-payloads` docs (EN + ES) and its entry in `mkdocs.yml` (nav + `nav_translations`).
- Update `mkdocs.yml` to expose the new `Decorators` reference and `Decorator Bot` example in both languages.

---

## [2.0.0] - 2026-03-02

### BREAKING

- **Baileys**: upgrade from v6.7.18 to v7.0.0-rc.9
- **API surface**: constructors, interfaces, and static methods changed significantly from published 1.4.0 (see 1.4.0 notes below)
- **All entry points** (`Contact.get`, `Chat.get`, `Message.get/list/count/send*`) now normalize any identifier format (JID, LID, phone) via `resolveJID()`

### Features

- **WhatsApp**: new public method `resolveJID(uid)` normalizes any identifier (JID `@s.whatsapp.net`, LID `@lid`, phone number) to JID
- **Contact**: `Contact.get(uid)` accepts JID, LID, or plain phone number
- **Chat**: static delegates `pin(cid, value)`, `archive(cid, value)`, `mute(cid, duration)`, `seen(cid)`, `remove(cid)`
- **Chat**: instance method `contact()` returns the associated Contact for 1:1 chats
- **Message**: all send statics accept optional `mid` parameter for quoted replies
- **Message**: instance send methods `text()`, `image()`, `video()`, `audio()`, `location()`, `poll()` that reply to the current message
- **WhatsApp**: listen to Baileys v7 `lid-mapping.update` event for bidirectional LID/PN persistence

### Docs

- Align all 33 documentation files with actual source code API
- Fix phantom static methods (`Message.react()`, `Chat.members()`, `Message.forward()`) in examples
- Fix internal links in ES docs pointing to EN versions
- Fix storage schema documentation (index format, directory structure)

### Internal

- Replace `proto.Message.AppStateSyncKeyData.fromObject()` with `.create()` (Baileys v7)
- Remove all unnecessary type casts in WhatsApp.ts (Baileys v7 Contact/Chat types are properly typed)
- Persist LID inverse index (`lid/{lid}` -> jid) on contact upsert/update and via `lid-mapping.update`

---

## [1.4.0] - 2026-03-02

Version bump only. No code changes from 1.3.0.

---

## [1.3.0] - 2026-03-02

### Changes

- **build**: replace esbuild with `tsc` + `tsc-alias` for dual ESM/CJS output (6b207ba)
- **ci**: add `.github/workflows/publish.yml` with conditional npm publish (6b207ba)
- **chore**: align `.prettierrc` to standard across `@arcaelas` packages (6b207ba)
- **refactor**: migrate all imports to `~/` path aliases (6b207ba)
- **chore**: replace `eslint.config.js` with `eslint.config.mjs` (6b207ba)
- **chore**: add `prepublishOnly` (build + version bump) and `postpublish` (cleanup) scripts (6b207ba)

### Removed

- `esbuild.js` build script

---

## [1.2.3] - 2026-02-11

### Features

- **Message**: add `stream()` method returning a `Readable` for piping media directly to S3 without loading full file in RAM (8723dcd)
- **Message**: refactor `content()` to consume `stream()` internally with chunk collection and engine caching (8723dcd)

Closes #4.

---

## [1.2.2] - 2026-02-09

Version bump only.

---

## [1.2.1] - 2026-02-09

### Fixes

- Fix indentation in raw chat object construction in `WhatsApp.ts` (c9b4be1)
- Add explicit `Buffer<ArrayBuffer>` cast in media download (c9b4be1)

---

## [1.2.0] - 2026-02-09

### Changes

- Regenerate `yarn.lock` with updated dependency tree (~1900 lines changed)
- Update `.gitignore`

---

## [1.1.1] - 2026-02-08

Version bump only.

---

## [1.1.0] - 2026-02-08

### Features

- **core**: rewrite WhatsApp, Chat, Contact, Message using factory pattern with context binding (1a23067)
- **store**: add `RedisEngine` as persistence driver (2fcca99)
- **store**: add `Engine` interface with delete-by-prefix support (bb83f4f, 2fcca99)
- **Chat**: add `_last_messages()` helper for `chatModify` operations (2abb314)
- **Chat**: `pin()`, `archive()`, `mute()` now include `lastMessages` parameter (2abb314)
- **Chat**: `seen()` with correct message reference (2abb314)

### Docs

- Add MkDocs documentation site with full API reference and examples (1a23067)
- Add i18n support with English/Spanish translations (6fdcf88)
- Add banner image and branding (6fdcf88)
- Add schema documentation (`docs/schema.md`) (2fcca99)
- Fix API documentation to match actual implementation (d3ff0bf)

### Refactor

- Adopt scoped function pattern to fix TS4094 circular reference (2abb314)
- Simplify `FileEngine` to single persistence driver (1a23067)
- Improve code structure and readability (4a5d8d1)

### Removed

- `MemoryEngine` driver
- `S3Engine` driver

Closes #2.

---

## [1.0.21] - 2025-07-26

- feat: add `seen()` method to Message (6065b05)
- feat: mark `forward()` and `delete()` as deprecated (6065b05)

---

## [1.0.20] - 2025-07-26

- feat: implement Contact model with full event handling (83a5986, 07272cd)
- refactor: separate socket event handlers for better organization (07272cd)
- docs: add initial CHANGELOG (16dcc3c, 7b8cf17)

---

## [1.0.19] - 2025-07-26

- refactor: introduce `raw` getter for message data access (157490f)
- refactor: implement resource release pattern in chat and message methods (15be77f)
- feat: add message author info and improve mutex release handling (7fa54cc, b12da52)
- fix: add release calls to socket operations (7f8a2dc)

---

## [1.0.18] - 2025-07-25

- feat: add message role, type detection, and content retrieval methods (5273d4c)

---

## [1.0.17] - 2025-07-25

- feat: implement cache system and automatic reconnection with `node-cache` (e458423)

---

## [1.0.16] - 2025-07-25

- feat: add 5-second delay before requesting pairing code (180dcb1)
- fix: disable pairing code request, return NO-CODE placeholder (02b9c26)

---

## [1.0.15] - 2025-07-25

- feat: configure macOS browser agent and add message retrieval handler (5f82eff)
- feat: emit socket events to process middleware with store context (9f8a033)

---

## [1.0.14] - 2025-07-25

- refactor: simplify WhatsApp connection handling and remove unused imports (ad6a158)

---

## [1.0.13] - 2025-07-25

- fix: move store initialization after options configuration (9ed0bd0)

---

## [1.0.12] - 2025-07-25

- refactor: optimize WhatsApp connection flow and remove redundant event emissions (616a989)

---

## [1.0.11] - 2025-07-25

- fix: await socket connection before requesting pairing code (7bd91f4)

---

## [1.0.10] - 2025-07-25

- refactor: simplify WhatsApp login to code-based authentication only (c52fd97)

---

## [1.0.9] - 2025-07-25

- fix: improve socket connection handling with explicit state check and longer timeout (a08e55f)

---

## [1.0.8] - 2025-07-25

- fix: make browser option conditional in WASocket configuration (b7c7b48)

---

## [1.0.7] - 2025-07-25

- feat: allow custom browser description in WhatsApp client initialization (4ccad93)

---

## [1.0.6] - 2025-07-25

- chore: minor adjustments (740e719)

---

## [1.0.5] - 2025-07-25

- refactor: optimize event handling and add process event emission (57a77ec)

---

## [1.0.4] - 2025-07-25

- docs: add JSDoc comments to WhatsApp class methods and interfaces (c538750)

---

## [1.0.3] - 2025-07-25

- refactor: simplify store interface with match pattern and unset operations (860ea49)
- refactor: optimize chat message retrieval and standardize store operations (cdf6815)
- refactor: optimize message retrieval with match pattern (8da294d)
- feat: add `chat()` method to Message class (35389d8)
- docs: JSDoc comments to Message, Chat, Base classes (ec56c32, 0bd5cb0, f51b081)

---

## [1.0.2] - 2025-07-25

- docs: remove baileys peer dependency from installation instructions (7cc4344)

---

## [1.0.1] - 2025-07-25

- feat: initial WhatsApp client with Chat, Message, Contact models and Store (44530cd, 5b6971d, 329e091)

---

## [1.0.0] - 2025-07-25

- feat: initial project setup (1240d17)
