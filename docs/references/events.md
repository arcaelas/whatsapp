# Events

`WhatsApp` exposes a typed event API on the instance itself. Use `wa.on(event, handler)` to
subscribe; the call returns an **unsubscribe function** so you can detach the listener without
keeping a reference to the original handler. `wa.once(event, handler)` works the same way and
auto-detaches after the first fire.

Every event payload ends with the `WhatsApp` instance as the **last argument**, which makes
inline handlers ergonomic without closing over `wa` from the outer scope.

---

## Import

```typescript title="ESM / TypeScript"
import { WhatsApp, FileSystemEngine } from '@arcaelas/whatsapp';

const wa = new WhatsApp({ engine: new FileSystemEngine('./data/wa') });
```

---

## API

| Method                 | Returns        | Description                                                            |
| ---------------------- | -------------- | ------------------------------------------------------------------------ |
| `wa.on(event, h)`      | `() => void`   | Registers a listener. Call the returned function to detach it.          |
| `wa.once(event, h)`    | `() => void`   | Registers a one-shot listener. Returned function detaches it early.     |
| `wa.off(event, h)`     | `this`         | Removes a previously registered listener.                               |
| `wa.emit(event, …)`    | `boolean`      | Emits an event; `true` when listeners were present.                     |

```typescript title="Subscribe and unsubscribe"
const off = wa.on('message:created', (msg, chat) => {
    console.log(`[${chat.id}] ${msg.caption()}`);
});

// later
off();
```

---

## Connection

| Event           | Signature            | Fires when…                                                                  |
| --------------- | -------------------- | ---------------------------------------------------------------------------- |
| `connected`     | `[wa]`               | The socket reaches `connection === 'open'` and the session is ready.         |
| `disconnected`  | `[wa, farewell]`     | A non-transient close occurs after the session was online (engine cleanup is already complete when this fires). `farewell` says why: `{ code, reason, expired, detail }`. |
| `error`         | `[error, wa]`        | A failure that does not drop the connection but the consumer needs to know, such as `ERR_OTP_EXPIRED` (the `code` property carries the identifier). |
| `history:synced` | `[wa]`             | Once per connection, when the pending notifications and —on the first connection after linking— the recent history are done. History messages are stored without `message:created`; the live messages that arrived before this event were held in arrival order and are emitted right after it. Without any signal it fires on its own after 30 s with no history chunk nor pending message. |

!!! info "Transient closes are silent"
    The protocol-mandated `restartRequired` (status `515`) right after the initial sync does
    **not** trigger `disconnected`. The library reconnects with zero delay and the consumer
    sees an uninterrupted session. `disconnect({ silent: true })` also mutes the event for that
    specific close.

```typescript title="Connection lifecycle"
wa.on('connected',    (client) => console.log('online'));
wa.on('disconnected', (client, farewell) => console.log('offline', farewell.reason, farewell.code, farewell.expired));
wa.on('error',        (error) => console.error(error.code, error.message));
```

---

## Contacts

| Event              | Signature                  | Fires when…                                                            |
| ------------------ | -------------------------- | ---------------------------------------------------------------------- |
| `contact:created`  | `[contact, chat, wa]`      | A new contact is upserted, or auto-created from an inbound message.    |
| `contact:updated`  | `[contact, chat, wa]`      | A contact's name, notify, image, status or LID changes; also when `content()` reads a bio different from the stored one, and when the contact leaves the address book —from the phone or with `rename(null)`—: the card stays without its address-book name, right after `contact:removed`. |
| `contact:removed`  | `[contact, chat, wa]`      | The contact leaves the address book —from the phone or with `rename(null)`—, right before its `contact:updated`: `contact` is the card already without its address-book name, and card, chat and messages are kept. It fires once per removal, only when the card had an address-book name. |
| `contact:deleted`  | `[contact, wa]`            | A contact card leaves the engine: the one stored under the LID, once WhatsApp reveals its phone and the card merges into the phone's. |
| `contact:presence` | `[contact, action, wa]`    | Someone came online, went offline, is typing or recording. Only arrives for contacts subscribed with `contact.sub()`; `action` is one of `online`, `offline`, `typing`, `recording` —stopping typing or recording arrives as `online`—, and `offline` stores the contact's last seen in `contact.seen`. |

The `chat` argument is the contact's 1:1 chat (built from the cache when needed), so you can reply
or fetch history without an extra lookup.

```typescript title="Greet new contacts"
wa.on('contact:created', async (contact, chat, client) => {
    await client.Message.text(chat.id, `Welcome, ${contact.name}!`);
});
```

---

## Chats

| Event              | Signature        | Fires when…                                                                              |
| ------------------ | ---------------- | ---------------------------------------------------------------------------------------- |
| `chat:created`     | `[chat, wa]`     | A new chat is upserted, or auto-created from an inbound message.                         |
| `chat:deleted`     | `[chat, wa]`     | Baileys reports a chat deletion (`chats.delete`), or a chat stored under a LID is merged into its phone chat. |
| `chat:pinned`      | `[chat, wa]`     | The chat goes from unpinned to pinned.                                                   |
| `chat:unpinned`    | `[chat, wa]`     | The chat goes from pinned to unpinned.                                                   |
| `chat:archived`    | `[chat, wa]`     | The chat goes from unarchived to archived.                                               |
| `chat:unarchived`  | `[chat, wa]`     | The chat goes from archived to unarchived.                                               |
| `chat:muted`       | `[chat, wa]`     | The chat goes from unmuted to muted: a `muteEndTime` in the future, or `-1` (forever).   |
| `chat:unmuted`     | `[chat, wa]`     | The chat goes from muted to unmuted: `muteEndTime` cleared or in the past.               |
| `chat:updated`     | `[chat, wa]`     | A group changed its name or description.                                                 |
| `chat:joined`      | `[chat, contacts, wa]` | People entered a group — invited, added or joined by link. `contacts` says who.     |
| `chat:left`        | `[chat, contacts, wa]` | People left a group or were removed, the account included.                          |
| `chat:promoted`    | `[chat, contacts, wa]` | People became group admins.                                                         |
| `chat:demoted`     | `[chat, contacts, wa]` | People lost the admin role.                                                         |
| `chat:presence`    | `[chat, contact, action, wa]` | Like `contact:presence`, with the chat where it happens: the contact's 1:1, or the group where a participant types or records. A group's presence arrives once it is subscribed with `chat.sub()`. |
| `chat:changed`     | `[chat, change, wa]` | Tells what changed, next to `chat:updated`: `name`, `description`, `photo`, `announce`, `restrict`, `ephemeral`, `unread` (marked read or unread, not the arrival of messages) or `cleared` (only from `chat.clear()`: baileys does not report a clearing made from the phone). `photo`, `announce` and `restrict` arrive with WhatsApp's notice, also for own changes. |
| `chat:invited`     | `[chat, inviter, invitation, wa]` | A message brings an invitation to a group. `invitation` is `{ code, expires_at, message }`, where `message` is a `wa.Message.Invite`; `wa.Chat.join(invitation.message)` accepts it. History messages and own invitations do not emit it. |

The six pin, archive and mute events fire only when the value really changes: a change made with
`chat.pinned()`, `chat.archived()` or `chat.muted()` emits them as soon as WhatsApp accepts it, and
one made from another device, with WhatsApp's echo; the echo of an own change finds no difference
and does not repeat them.

```typescript title="Audit chat moderation"
wa.on('chat:archived',   (chat) => console.log('archived',   chat.id));
wa.on('chat:unarchived', (chat) => console.log('unarchived', chat.id));
wa.on('chat:muted',      (chat) => console.log('muted until', chat.muted()));
wa.on('chat:joined',     (chat, people) => console.log(people.map((who) => who.name), 'joined', chat.name()));
wa.on('chat:promoted',   (chat, people) => console.log(people.map((who) => who.name), 'now admin in', chat.name()));
```

---

## Messages

| Event                | Signature                       | Fires when…                                                                       |
| -------------------- | ------------------------------- | --------------------------------------------------------------------------------- |
| `message:created`    | `[message, chat, wa]`           | A new message is stored: inbound, or outbound from the phone or another linked device. The messages sent through this library do not emit it. |
| `message:updated`    | `[message, chat, wa]`           | A message is edited, its status changes, a poll vote or an event response is decrypted, or it is pinned or unpinned. |
| `message:deleted`    | `[message, chat, wa]`           | A message is revoked (`protocolMessage.REVOKE`). The document stays, flagged with `revoked_at`. |
| `message:reacted`    | `[message, chat, emoji, contact, wa]` | A reaction arrives. `emoji` is `''` when the reaction is removed; `contact` is who reacted, so an own echo is told apart from a real reaction. |
| `message:starred`    | `[message, chat, wa]`           | A message is starred.                                                             |
| `message:unstarred`  | `[message, chat, wa]`           | A message is unstarred.                                                           |
| `message:forwarded`  | `[message, chat, wa]`           | A newly stored message arrived forwarded (`forward()` is `true`) (it is emitted right after `message:created`). |
| `message:seen`       | `[message, chat, wa]`           | A read or play receipt is observed for the message.                               |
| `message:edited`     | `[message, chat, wa]`           | The text or caption of a message changed by an edit (next to `message:updated`). |
| `message:pinned`     | `[message, chat, wa]`           | A message is pinned in the chat (next to `message:updated`).                      |
| `message:unpinned`   | `[message, chat, wa]`           | A message is unpinned (next to `message:updated`).                                |
| `message:voted`      | `[message, chat, voter, options, wa]` | A poll vote is decrypted. `options` holds the chosen option names; an empty list withdraws the previous vote. Each vote fires once. |
| `message:responded`  | `[message, chat, contact, response, guests, wa]` | An event response is decrypted: `response` is `'yes'`, `'no'` or `'maybe'` and `guests` the extra guests. |
| `message:receipt`    | `[message, chat, contact, status, wa]` | A recipient of an own message reaches a new level: `status` is `'delivered'`, `'read'` or `'played'`. In groups WhatsApp sends the playback as a read. The receipts of the other own devices do not count. |

```typescript title="React-when-mentioned bot" hl_lines="2"
wa.on('message:created', async (msg, chat) => {
    if (!msg.me && msg.caption().toLowerCase().includes('@bot')) {
        await msg.text('here!');
    }
});

wa.on('message:reacted', (msg, chat, emoji, who) => {
    console.log(`${who.name} reacted ${emoji || '∅'} on ${msg.id}`);
});
```

!!! warning "Guard against your own messages"
    `message:created` also fires for what the account sends from the phone or another linked
    device, with `msg.me` set to `true`. Without a `!msg.me` check a bot answers the messages of its
    own account.

---

## Statuses

| Event          | Signature      | Fires when…                                                     |
| -------------- | -------------- | ----------------------------------------------------------------- |
| `feed:created` | `[feed, wa]`   | A status arrives, or you publish one with `Feed.create()`.           |
| `feed:updated` | `[feed, wa]`   | The status is marked as viewed, by `seen(true)` or by a read receipt, or someone reacts to it. |
| `feed:reacted` | `[feed, emoji, contact, wa]` | Someone reacts to the status (next to `feed:updated`). `emoji` is `''` when the reaction is removed; `contact` is who reacted, so an own echo is told apart from a real reaction. |
| `feed:deleted` | `[feed, wa]`   | The author revokes the status.                                   |
| `feed:viewed`  | `[feed, contact, wa]` | Someone views an own status for the first time; `contact` is who.  |

Status broadcasts never emit `message:*`, and their payload carries **no chat**. See
[Feed](feed.md).

```typescript title="Watch statuses"
wa.on('feed:created', async (post) => {
    console.log((await post.author()).name, post.caption);
    await post.seen(true);
});

wa.on('feed:reacted', (post, emoji, who) => {
    console.log(`${who.name} reacted ${emoji || '∅'} on status ${post.id}`);
});
```

---

## Catalogs

| Event             | Signature       | Fires when…                                                                                     |
| ----------------- | --------------- | ----------------------------------------------------------------------------------------------- |
| `catalog:updated` | `[catalog, wa]` | A later download of a business catalog brings something different for that collection.         |

The downloads after the first one happen in the background, when `contact.catalog()` reads a stored
catalog older than 24 hours. The first download of a business and a collection that did not exist
before do not emit it. `catalog.sub()` narrows it down to one catalog. See [Catalog](catalog.md).

```typescript title="Follow catalog changes"
wa.on('catalog:updated', async (catalog) => {
    console.log((await catalog.contact()).name, catalog.name, catalog.updated_at);
});
```

---

## Listening to every event

Because the event names form a known set, you can attach a listener to each of them with a
single loop. The example below logs every event flowing through the client — useful for
debugging.

```typescript title="Trace all events"
import { WhatsApp, FileSystemEngine } from '@arcaelas/whatsapp';

const wa = new WhatsApp({ engine: new FileSystemEngine('./data/wa') });

const events = [
    'connected', 'disconnected', 'error', 'history:synced',
    'contact:created', 'contact:updated', 'contact:removed', 'contact:deleted', 'contact:presence',
    'chat:created', 'chat:updated', 'chat:deleted', 'chat:presence', 'chat:changed', 'chat:invited',
    'chat:joined', 'chat:left', 'chat:promoted', 'chat:demoted',
    'chat:pinned', 'chat:unpinned',
    'chat:archived', 'chat:unarchived',
    'chat:muted', 'chat:unmuted',
    'message:created', 'message:updated', 'message:deleted',
    'message:reacted',
    'message:starred', 'message:unstarred',
    'message:forwarded', 'message:seen', 'message:receipt',
    'message:edited', 'message:pinned', 'message:unpinned', 'message:voted', 'message:responded',
    'feed:created', 'feed:updated', 'feed:reacted', 'feed:deleted', 'feed:viewed',
    'catalog:updated',
] as const;

for (const event of events) {
    wa.on(event, (...args) => {
        console.log(`[${event}]`, args.length, 'args');
    });
}

await wa.connect((qr) => console.log('QR length:', (qr as Buffer).length));
```

---

## `once` semantics

`wa.once(event, handler)` fires at most once and then auto-detaches. The function returned by
`once` lets you cancel the subscription before the event ever arrives:

```typescript title="Wait for the first message"
const cancel = wa.once('message:created', (msg, chat) => {
    console.log('first message:', chat.id, msg.caption());
});

// Optional: bail out before any message arrives.
setTimeout(cancel, 60_000);
```

---

## Payload shape

!!! info "Entity, context, client"
    Every payload follows the same order: the **artifact** first, its **context** in the middle
    (the chat, and the emoji for reactions), and the **client** last.

    - `message:*`         → `[message, chat, wa]`
    - `message:reacted`   → `[message, chat, emoji, contact, wa]`
    - `contact:*`         → `[contact, chat, wa]`
    - `contact:deleted`   → `[contact, wa]`
    - `contact:presence`  → `[contact, action, wa]`
    - `chat:*`            → `[chat, wa]`
    - `chat:joined` / `chat:left` / `chat:promoted` / `chat:demoted` → `[chat, contacts, wa]`
    - `feed:*`            → `[feed, wa]`
    - `feed:reacted`      → `[feed, emoji, contact, wa]`
    - `feed:viewed`       → `[feed, contact, wa]`
    - `catalog:updated`   → `[catalog, wa]`
    - `connected`         → `[wa]`
    - `disconnected`      → `[wa, farewell]`
    - `error`             → `[error, wa]`
