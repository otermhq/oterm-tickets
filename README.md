# oterm tickets

Problems and ideas for [oterm](https://oterm.net), a fast, keyboard-first terminal for macOS, Windows and
Linux. There is no source code here.

| I want to | Go to |
|---|---|
| report something that doesn't work | [Report a problem](https://github.com/otermhq/oterm-tickets/issues/new?template=1_problem.yml) |
| suggest something new or better | [Suggest an idea](https://github.com/otermhq/oterm-tickets/issues/new?template=2_idea.yml) |
| report a security hole | [Report it in private](https://github.com/otermhq/oterm-tickets/security/advisories/new), never in a ticket |
| download oterm | [oterm.net/download](https://oterm.net/download) |

You need a free GitHub account to open a ticket.

> **Tickets are public.** Leave out passwords, keys, server names and private output, in screenshots too.

## Before you open a ticket

1. Try the [latest version](https://oterm.net/download). It may be fixed already.
2. [Search the tickets](https://github.com/otermhq/oterm-tickets/issues?q=is%3Aissue), closed ones too. If
   yours is there, add your version, your system and what you know to it.

## What to write

One problem per ticket. These four let us find it:

1. **What the problem is.** What happened, and what you expected instead. Copy the exact text of an error.
2. **Your oterm version.** In oterm, open Help > About oterm and click "Copy" beside the version, then
   paste it into the ticket. Remove the line that starts with `base dir`: it can hold your user name.
3. **Your system and its version,** such as macOS 15.2, Windows 11 or Ubuntu 24.04.
4. **How to reproduce it.** Each step from opening oterm until it goes wrong, and whether it happens every
   time.

A screenshot or a short video helps when the problem is something you see.

### An example

> **Title:** The tab's name is cut off after I rename it
>
> **What happened, and what did you expect?** I renamed a tab to "backup server" and it shows "backup s".
> I expected the whole name, since there is room for it.
>
> **oterm version:** 1.0.1
>
> **System:** macOS 15.2
>
> **How can we repeat it?**
> 1. Open oterm with one tab.
> 2. Rename the tab to "backup server" and press Enter.
> 3. The name is cut off. It happens every time.

"Tabs don't work" is hard to act on: it doesn't say what went wrong, where, or how to see it.

## What happens next

We read the ticket and may ask you a question in it, so keep GitHub's notifications on. When it is fixed,
the ticket is closed.
