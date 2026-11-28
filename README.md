<a name="readme-top"></a>

<div align="center">

# Educational Keylogger (Safe & Consent-Based)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ali%20Abbas%20Qazi-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ali-abbas-qazi/)
[![GitHub](https://img.shields.io/badge/GitHub-Ali--Abbas--Qazi-181717?style=flat&logo=github&logoColor=white)](https://github.com/Ali-Abbas-Qazi)

*A transparent demonstration of how software keystroke logging works, built to understand the threat and defend against it.*

</div>

> [!WARNING]
> **For education and defence only.** This tool is deliberately **not** stealthy. It asks for consent, runs in a visible window, logs only to a local file, and sends nothing anywhere. Run it only on **your own computer**, on **your own keyboard**. Recording another person's keystrokes without their knowledge is illegal in most countries.

| | |
|---|---|
| **Project** | Task 2 — Key Logging (Controlled, Educational) |
| **Internship** | Arch Technologies — Cyber Security (Remote) |
| **Language** | Python 3 · pynput |
| **Author** | Ali Abbas Qazi |
| **Category** | Malware Analysis · Endpoint Security · Awareness |

<div align="justify">

This project simulates a basic keylogger in a safe, controlled way to understand how keystroke logging works and how to defend against it. The point of the task is not the tool itself, which is short and simple, but the analysis: how real keyloggers spread, how they are detected, and what stops them.

</div>

---

## Why This Build Is Safe

The whole design makes it impossible to mistake for real spyware. That contrast is the main teaching point.

| This educational tool | A malicious keylogger |
|---|---|
| Shows a banner and asks you to type `YES` to consent | Hides completely; the victim never knows |
| Runs in a visible console with a live keystroke count | Runs silently in the background |
| Writes only to a local file in its own folder | Sends logs to the attacker over the network |
| Does not auto-start or hide its process | Installs itself to start with the computer |
| Records a session header with consent and time | Keeps no record and tries to leave no trace |

---

## Demonstration

<p align="center">
  <img src="screenshots/01_console_session.png" alt="Keylogger console session" width="90%">
  <br><sub>The keylogger running in plain sight — consent prompt, live keystroke count, and a clean stop on ESC.</sub>
</p>

---

## How It Works

The tool uses `pynput`, which provides a cross-platform keyboard listener. Every key press calls `on_press()`. Printable keys are written as-is; special keys such as Enter, Tab and Backspace are written in a readable form like `[BACKSPACE]`. A running count is printed to the screen so the tool is never hidden, and pressing **ESC** stops it and saves the log.

```python
def on_press(key):
    global count
    if key == keyboard.Key.esc:
        return False                 # ESC stops the listener
    write(format_key(key))           # append to the local log file
    count += 1
    print(f"\r[*] Keystrokes captured this session: {count}", end="")
```

---

## Installation and Usage

```bash
pip install pynput
python3 keylogger.py
```

1. Read the banner. Type `YES` to confirm it is your own machine.
2. Type anything in your own applications. The console shows a live count.
3. Press **ESC** to stop. The tool saves `keylog.txt` and prints the path.
4. Open `keylog.txt` to see what a keylogger would have captured.

> On Linux, key capture needs access to the input layer, so run it from a normal desktop session. On macOS, grant the terminal **Accessibility** permission. On Windows, no extra setup is needed.

---

## What the Log Looks Like

<p align="center">
  <img src="screenshots/02_logfile.png" alt="Captured log file" width="88%">
  <br><sub>The local log file. Ordinary typing, special keys and even a typed password are all recorded in clear text.</sub>
</p>

```
===== Session started 2026-11-28 18:42:10 (educational demo, user consented) =====
Dear team, the quart[BACKSPACE]erly report is attached.
My password is Hunter2!    Thanks
===== Session ended 2026-11-28 18:43:55 - 71 keystrokes =====
```

Notice the password sitting in clear text. The keylogger reads keys **before** any website encrypts them, which is why HTTPS does not protect against it, and why the defences below matter.

---

## How Real Keyloggers Spread

- **Phishing** — an email attachment or link that installs it when opened
- **Fake downloads** — bundled inside software from an untrusted site
- **Physical access** — a dropped USB, or a hardware logger on a shared PC
- **Malware chains** — downloaded as a second stage by other malware

---

## Defences

No single control stops every keylogger, so defence is layered.

| Defence | Why it helps |
|---|---|
| **Multi-factor authentication** | A stolen password alone is not enough to log in — this blunts the keylogger's main goal |
| **Antivirus / EDR** | Catches most known software keyloggers |
| **Network monitoring** | Most keyloggers send logs out; unexpected uploads give them away |
| **Careful installs** | They usually arrive via phishing or fake downloads |
| **Password managers** | Fill credentials without typing them, so there is nothing to capture |
| **Patching** | Stops malware using known holes to install in the first place |
| **Physical checks** | Spot hardware loggers on shared or public computers |

---

## Repository Structure

```
Arch_Keylogger/
├── keylogger.py           # the educational keylogger
├── README.md
├── report/
│   └── Ali_Abbas_Qazi_Cyber_Security_Keylogger.pdf
└── screenshots/           # console session and log file
```

---

## Disclaimer

This code is provided for educational purposes only, to study keylogging as a threat and how to defend against it. The author does not condone or take responsibility for any misuse. Use it only on systems you own or are explicitly authorised to test.

<div align="right"><a href="#readme-top">↑ Back to top</a></div>
