# Lite Cliper

Local video clipping tool for Android (Termux) supporting English, Hindi, and Hinglish.

## Requirements
- Android phone with **Termux** (recommended from F-Droid or GitHub Releases)
- Enough free storage for video downloads, Whisper models, and rendered clips

## Quick Start (Termux)

1. **Allow storage access and install `git`:**
   ```bash
   termux-setup-storage
   pkg update && pkg install -y git
git clone https://github.com/itznaveenchaudhary/Lite-clipper.git
cd Lite-clipper
unzip lite-cliper.zip
(When it asks replace README.md? [y]es, [n]o, [A]ll, [N]one, [r]ename:, type n and press Enter to keep the new README.md from GitHub.)
bash setup.sh
termux-wake-lock
python app.py
At startup, it will ask about your API key:
​Enter 1 to paste a Gemini API key (for cloud features like Gemini Hinglish Romanization).
​Enter 0 to run in local-only mode without an API key.
Then open your browser(chrome recomended)
http://127.0.0.1:8765


you can report the bugs always opened for suggestion 
I am a new developer trying to figure out everything 
I hope it help you
:)
