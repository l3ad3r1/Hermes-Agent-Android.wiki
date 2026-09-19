# Bots and the Chief of Bots

The **Bots** screen (Home → Bots) is one place to chat with and manage every bot the
phone knows about, wherever it runs.

## Kinds of bot

| Badge | Kind | Where it runs |
|-------|------|---------------|
| **L** | Local | An on-device persona: a name and a system prompt, answered by the phone's own model through the local orchestrator. Created in the app; stored on the phone. |
| **D** | Desktop | A profile on your PC's Hermes gateway (`/p/<profile>/...`). Its scheduled jobs, approvals and a chat with its agent. |
| **C** | Chief of Bots | One hybrid bot with two brains in a single thread (below). |

The badge turns **green** when the bot is reachable and **red** when it is not. A
desktop bot needs the PC gateway; a local bot needs the on-device model; the Chief is
online if either is. Each bot's tab is an animated Bloub that reacts to the time of
day; the tab shows only the Bloub, and the bot's name appears in the composer
("Talk to <name>").

## Chief of Bots

The Chief is the gateway's `default` agent **and** the phone's own model, sharing one
conversation:

- **PC brain** — the real tools (mail, calendar, Drive, code, the computer). It is told
  who it is by a *charter* sent as per-run `instructions` on `/v1/runs`, applied as an
  ephemeral system prompt. Nothing on the PC is edited, so the same agent behaves as
  usual when reached from Telegram or its cron jobs.
- **Phone brain** — the on-device model, given a short persona and the `manage_bots`
  tool. It is the only side that can create or remove the bots that live on the phone.

Each message is routed once: an attachment or a bot-management request goes to the
phone; anything else goes to the PC while it is reachable; if the PC is down or fails
mid-request, the phone answers so the Chief always replies.

**Naming.** Long-press the Chief's tab and choose **Rename**. The name is written into both prompts and it
answers to it. A blank name restores *Chief of Bots*.

### What the app does itself

A 1B on-device model was unreliable at tool use (it created a bot about one time in
three, removed none, and invented lists). So for these requests the app answers or acts
directly, with no model, and keeps the normal confirmation:

| You say | The app |
|---------|---------|
| "list my bots", "which bots do I have?" | Lists phone bots and the PC bots added here. |
| "create a bot named Scribe that takes meeting notes" | Creates a local bot (with that purpose as its prompt). |
| "remove the bot named scribe", "delete the scribe bot" | Removes that local bot. |
| "find the bots on my PC" | Looks over the connected gateway for bots not yet added and offers them. |
| "yes" / "no" / "add redditbot" (after an offer) | Adds them, or leaves them out. |

Looser or compound requests ("create a bot for reminders", "create one and remove
another") still go to the model. Create and remove pass through the same
Allow/Deny confirmation as the `manage_bots` tool; with **Auto-approve phone actions**
on they are approved without asking.

## Connecting to a new desktop

The first time the phone connects to a gateway it has not looked over, the Chief posts
in its own thread: *"This PC has 2 bots that aren't in your tabs yet: …  Want me to add
them?"* Reply yes, no, or name the ones you want. It asks once per desktop, and only
marks the desktop as done once it could actually reach it.

Discovery uses `GET /api/profiles` on the gateway (names, display names, descriptions of
the profiles it serves). **Upstream `hermes-agent` does not have this endpoint.** It is a small patch to
`gateway/platforms/api_server.py`, packaged with a reversible installer as
[hermes-gateway-profiles](https://github.com/l3ad3r1/hermes-gateway-profiles): clone it, run `python apply.py`, restart the gateway. On a gateway without
it the app falls back to probing a few common names, so a bot with any other name has to
be added by hand with **+**.

## Chat threads and history

Every bot's Chat tab has a bar at the top, like the main chat: a **history** button, the
current thread's name, and **+** for a new chat.

- A bot's first conversation is its **Original chat**; later ones are named after their
  first message.
- Starting a new thread with a PC bot is a new gateway session, so it does not remember
  the previous one. A phone bot or the Chief's phone side gets a clean history.
- **+** does nothing while the chat on screen is empty; both buttons are disabled while a
  reply is arriving.
- Thread ids are the bot's conversation id, `#`, and a fresh id, so anything that
  recognises "a chat with this bot" compares the part before the `#`.

## Stop, voice and attachments

Stop ends a reply on the phone and, for a PC bot, cancels the run on the gateway too. The
composer is the same pill as the main chat: attachments (sent to the phone side), dictation
and a hands-free voice loop (tap the mic for a session, long-press for dictation), and the
reasoning-effort selector.

See also: [Tools](Tools) (`manage_bots`, `desktop_bots`), [Security & approvals](Security-and-Approvals),
[Settings](Settings), [Known issues](Known-Issues).
