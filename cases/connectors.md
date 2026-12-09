# Connectors: a personal assistant across mail, chat and documents

*Open source, 2026. Self-hosted MCP servers for Claude. [Install page](https://claude.ai/artifact/6J6RySAw4v7bc1gdqpWV6L)*

## The idea

Official connectors give a model one account of one service at a time. That is enough to answer "what is in my inbox", and not enough to do a real errand, because real errands cross services: the lease arrives on WhatsApp, has to be filed in Drive, and goes out by email with two other documents merged into one PDF.

So I built the Google, WhatsApp and Telegram connectors as one system. They hand files to each other directly, they do the document work on the server, and none of it depends on the model having a code sandbox. The result behaves like a personal assistant, and it works the same from a phone or in voice mode as on a desktop.

```mermaid
flowchart LR
    U(["You, by text or voice"]) --> CL["Claude"]
    CL --> G["<b>Google</b><br/>Gmail, Calendar, Drive, Sheets<br/>several accounts"]
    CL --> W["<b>WhatsApp</b><br/>chats, groups, files"]
    CL --> T["<b>Telegram</b><br/>chats, channels, bots"]
    W <-. files .-> G
    T <-. files .-> G
    W <-. files .-> T
```

*Files travel between the servers directly (dotted lines), never through the model.*

| Connector | What it gives the model |
|---|---|
| [Google connector](https://github.com/romaxnova/g-spot-assistant) | Gmail, Calendar, Drive and Sheets across several Google accounts at once |
| [WhatsApp connector](https://github.com/romaxnova/whatsapp-connector) | Chats, groups and shared files, as a linked device |
| [Telegram connector](https://github.com/romaxnova/telegram-connector) | Chats, groups, channels, files and allow-listed bots |

Two more follow the same pattern for single domains: [immo-connector](https://github.com/romaxnova/immo-connector) (French property open data) and [idfm-connector](https://github.com/romaxnova/idfm-connector) (live Paris-region transport, answers short enough to be read aloud).

## What makes it different

**Files move between connectors, not through the model.** Each connector issues short-lived upload links and can push a file to another connector's link. "Save the PDFs from that Telegram channel to Drive" or "send my Drive file to Paul on WhatsApp" is a server-to-server transfer. No bytes pass through the model's output, so there is no size limit from the context window and no sandbox needed.

**Document work happens on the server.** PDF, Word, Excel and PowerPoint are read as text. Scans and photos go through text recognition, and voice notes come back as transcripts, all on the owner's own server. PDFs can be merged from photos, split, reordered, compressed and filled in as forms. A request like "make one PDF of the photos I just sent, fill in the form with my details and email it to the town hall" runs end to end in voice mode.

**Several accounts, one view.** Every Google tool takes an account alias, so one question covers every inbox, calendar and Drive, and a file can go from one account's mail into another account's Drive.

**It keeps working when the chat is closed.** Scheduled sends, follow-up tracking and a weekly digest run on the server.

## Safety

These servers feed the model text written by strangers, and they can send messages. Three layers deal with that:

- Sentences addressed to an AI are cut out of emails, messages and files before the model reads them.
- Messages that look like phishing arrive with a warning the model passes on.
- For 30 minutes after a suspicious message, a first message, email or share to a new recipient is held. The owner approves it on a page that shows exactly what would go out.

On top of that, mail to sensitive contacts (a lawyer, an administration, a landlord) is saved as a draft for review instead of being sent.

## Engineering notes

- **Token budget.** Outputs are compact by design: paginated lists, clipped bodies with offsets, HTML converted to text, tracking parameters removed.
- **Permissions.** Each tool carries read-only or destructive annotations, so per-tool approval settings work.
- **Operations.** One-click deploy templates, about 5 to 15 minutes each with no coding. Credentials and sessions are encrypted at rest. The largest server is about 46,000 lines of TypeScript with 59 test files.
- **Adoption.** Friends and family run their own copies. The install page above exists in English, French and Russian because of them.

## Stack

TypeScript, Node, Express, MCP over HTTP with OAuth, Docker, Railway
