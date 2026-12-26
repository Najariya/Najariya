# 2026-12-26: Four Macs, One Private Network

I have four Macs. Two are at home, one Mac mini is outside my home, and the MacBook Air travels with me. They now work as one system.

![Four Macs joined by Tailscale](../assets/four-macs.svg)

## How It Works

| Software | Its job |
| --- | --- |
| **AI tools** | I say in plain words what I want. Claude Code or Codex prepares the commands. |
| **SSH** | Opens the other Mac, checks that it is me, and passes the commands. |
| **Tailscale** | Finds the other Mac, wherever it is, and locks everything on the way. |

## What I Use It For

- The AI models run on the Mac Studio. I can use them from the other Macs.
- A Mac mini runs my software tests, so the Mac in front of me stays free.
- I can check and use the Mac mini outside my home without going there.

## What I Learnt

I do not come from a technical background. AI has really speeded up my learning. At each step I could ask, try, and learn by doing.

If you want to do the same, I have written a [step-by-step guide](https://naveenagrawal.in/labs/connect-your-computers). It has a check after every step, a list for when something fails, and a safety list.
