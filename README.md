# VoicePilot
Voice control for Windows that works offline after setup. A small speech model turns your voice into words, and fixed rules do the action. No chatbot, no cloud.

## 1. What you need
- Windows 10 or 11, 64-bit
- **A microphone.** Most desktop PCs have none built in, so use a headset or USB mic.
- Speakers, headphones or TV sound
- Internet once, for setup. A phone's USB tethering works.

## 2. First-time setup
1. Install Python (64-bit) from python.org. **Tick "Add Python to PATH".**
2. Extract the zip to `C:\VoicePilot`, so `app.py` is directly inside.
3. Double-click `setup.bat`. Wait until it finishes. Lines starting with `ERROR` mean something failed.
4. Double-click `check.bat` and speak when asked. Fix any `[FAIL]` line first.
5. Double-click `debug.bat`. A small window appears at the top right. The first run downloads the voice model (about 40 MB). Wait for "VoicePilot is ready".
6. Once everything works, use `start.bat` instead (no black window).

## 3. First test
| Say | Result |
|---|---|
| computer open notepad | Notepad opens, it replies "Sir, notepad is opened..." |
| start typing (within 8 seconds) | types what you say |
| stop dictation | ends typing |
| computer calculate twelve times five | says 60 |
| computer volume up three times | louder |
| computer skydive | mouse free-falls |
| computer goodbye | closes |

## 4. How to stop
"computer goodbye", **Ctrl+Alt+Q**, the Quit button, or the green tray icon. Emergency: push the mouse into the top-left corner (this pauses it).
Note: "pause" pauses your music. The **Pause / Resume** button pauses listening.

## 5. How it works
1. **Hear:** the mic sends sound in tiny pieces, 8 per second.
2. **Understand:** Vosk runs two listeners. One accepts any English. One expects only your commands, so it is better at them.
3. **Check:** the sentence must start with "computer". After a reply you get 8 seconds without it.
4. **Decide:** `pick()` chooses which listener to trust.
5. **Act:** a rule finds the matching function, which presses keys, moves the mouse or opens an app.
6. **Reply:** the window shows it and Windows speaks it. The mic is ignored while it speaks, so it doesn't hear itself.

**Why it is quick:** if both listeners agree on a known command and it stays unchanged for 0.6 seconds, it runs without waiting longer. Shutdown and restart are excluded and also ask "yes or no".

## 6. The files
| File | Job |
|---|---|
| `assistant.py` | All basic commands and the matching rules |
| `app.py` | Window, tray, voice, speed tricks, macros |
| `commands.json` | Your apps, websites and macros |
| `check.py` | Tests your setup |
| `setup / check / debug / start .bat` | Double-click shortcuts |
| `build.bat` | Optional: makes an `.exe` (in `dist`) |

## 7. The code ideas
**A dictionary of commands.** `COMMANDS["open"] = (open_app, True)` means the word "open" runs `open_app`, and `True` means it needs extra words ("notepad").

**Decorators.** `@command("flip coin")` above a function adds it to that dictionary.

**Matching (`run`)** tries: exact phrase, then phrase plus extra words, then a close spelling.

**Threads.** Three things happen at once: one listens, one speaks, and the main one draws the window. They pass messages through queues (waiting lines).

## 8. What you can say
- **Apps and web:** open ..., go to ..., search ..., youtube ..., wikipedia ..., map ...
- **Typing:** type ..., start typing, copy, paste, undo, save, select all
- **Browser:** new tab, close tab, reload, go back, zoom in, full screen
- **Windows:** minimize all, maximize, snap left, switch window, close window
- **System:** volume up, mute, next song, screenshot, lock screen, shutdown
- **Tools:** what time, calculate ..., set timer five minutes, take note ...
- **All of them:** "computer help"

## 9. Add your own
In `commands.json`, add an app, site or macro (a list of commands), then restart:

    "macros": {"homework time": ["go to wikipedia", "open notepad"]}

Or in `assistant.py`, above the "brain" section:

    @command("cheer me up")
    def cheer():
        say("You can do it, sir!")

## 10. If something goes wrong
| Problem | Try |
|---|---|
| "python is not recognized" | Reinstall Python and tick Add to PATH |
| Window closes or nothing happens | Run `debug.bat`, read the message or `voicepilot.log` |
| It hears nothing | Run `check.bat`; choose the mic in Windows sound settings |
| Wrong words | Move the mic closer, reduce noise, speak at normal speed |
| Still inaccurate | In `app.py`, set `MODEL = "vosk-model-en-us-0.22-lgraph"` (bigger, slower) |
| "click on ..." fails | Install Tesseract OCR (optional) |

## 11. Questions judges may ask
- **Is it AI?** The speech-to-text model is a neural network. Choosing actions is rule-based. There is no chatbot.
- **Why offline?** It keeps your voice on the PC and works without internet.
- **Why Vosk?** Small, gives words while you speak, and can be limited to command words.
- **Limits?** English only, noise causes mistakes, only programmed commands, and apps run as administrator may ignore it.
