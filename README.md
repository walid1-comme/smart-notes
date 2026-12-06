# Smart Notes by Walid

A call cockpit for Account Managers, Technical Account Managers and IT Account Managers.

Take notes during client calls and the tool does the admin work for you: every line is time-stamped and tagged, actions and dates are picked out, and at the end of the call you get a CRM note, a follow-up email and a handoff note ready to copy.

One HTML file. No install, no account, no server. Your notes stay in your own browser.

## Why I built it

In account management you often handle several calls back to back. Details from one call get mixed up with the next, follow-ups get lost, and writing the CRM note and the email after each call takes time. Smart Notes keeps each call on its own card and writes the first draft of the wrap-up for you.

## Features

- **Live notebook**: each line gets the call time and an automatic tag: Action, Risk, Win, Question or Tech. Force a tag with `/todo`, `/risk`, `/win`, `/q`, `/tech` (French: `/afaire`, `/risque`, `/accord`).
- **Call ribbon**: a live chart of the call's health over time, with every action, risk and win pinned on it. Click a pin to jump to the line.
- **Coverage by role**: 8 points to cover for each role (Account Manager, Technical AM, IT AM). They tick themselves when they come up in your notes, and the tool suggests the next question to ask.
- **Details picked out**: emails, phone numbers, ticket references, amounts, versions, API endpoints, and dates like "next Tuesday" or "fin du mois" turned into real dates.
- **Several calls in parallel**: each call has its own timer. Resuming one puts the others on hold. The next follow-up date shows on each call card.
- **Wrap-up in one click**: CRM note, follow-up email (formal or friendly tone) and handoff note for a colleague, in English or French.
- **English and French**: the whole interface switches language, and notes are understood in both.
- **Spell it back**: spells a name or email letter by letter in the NATO or French alphabet, and warns about common French name mix-ups (Mathieu / Matthieu, Lefebvre / Lefèvre...).
- **Quick lines** per role, **inline editing** (click a line), **undo**, **search across all calls**, **privacy blur** for screen sharing, **backup and restore**.

## How to use it

**Option 1: on your computer**

1. Download `index.html` (green Code button, then Download ZIP, or open the file and click the download icon).
2. Double-click it to open it in Chrome, Edge or Firefox.
3. Click "Clear them" in the left column to remove the sample calls, then start your first call.

**Option 2: your own online copy**

1. Click **Fork** at the top of this page.
2. In your fork, go to Settings, then Pages, choose the `main` branch and save.
3. After a minute your copy is live at `https://YOUR-USERNAME.github.io/smart-notes/`.

Even online, each person's notes are saved only in their own browser.

## Your data

- Notes are saved in your browser's local storage. Nothing is sent to any server.
- Clearing your browser data deletes your notes. Use **Copy a backup** (left column) to keep a copy, and **Restore** to load it back.
- Follow your company's rules on client data. The tool is a working notepad: move the final note into your CRM and delete the call when you are done.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Enter | Stamp the line |
| Ctrl/Cmd + K | Commands and search |
| Alt + 1 to 6 | Pick a tag (Auto, Action, Risk, Win, Question, Tech) |
| Alt + N | New call |
| Alt + P | Pause or resume the timer |
| Alt + W | Wrap up the call |
| Esc | Close a window |

## Make it yours

Everything is in `index.html`, so you can adapt it to your job:

- **Coverage points and questions**: edit the `ROLES` object (each item has an English name, a French name, the keywords that tick it, and the question to ask).
- **Quick lines**: edit `quick` inside each role.
- **Tag keywords**: edit `RX` (actions, risks, wins, tech).
- **Interface text**: edit the `T` object (`en` and `fr`).

Detection runs on keyword rules, so it works offline and always behaves the same way.

The sample calls use made-up companies and people.

## License

MIT. Use it, change it, share it.

Made by Walid Tadlaoui.
