# PyMultiTool

A Python desktop app that combines four small tools in one Tkinter window. I built it to practise GUI programming with external libraries.

![QR generator tab](screenshot.png)

| Tab | What it does |
|---|---|
| Data Form | Collects student details and saves them to `student_data.csv` |
| Speech App | Reads text aloud, and turns speech into text |
| QR Generator | Creates a QR code and saves it as a PNG image |
| MCQ Quiz | Multiple-choice quiz with a final score |

## Install

You need Python 3.9 or later.

```bash
git clone https://github.com/Abdelrhman2371999/PyMultiTool.git
cd PyMultiTool
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python pymultitool.py
```

On Ubuntu or Debian, install the system packages first:

```bash
sudo apt install python3-tk python3-dev portaudio19-dev espeak-ng
```

## Good to know

- Speech recognition uses Google's web service, so it needs an internet connection and sends the recorded audio to Google.
- Text-to-speech works offline. If no speech engine is installed, the rest of the app still works.
- `student_data.csv` holds personal details in plain text. Git ignores it, so it is not committed by mistake.

## Built with

[Tkinter](https://docs.python.org/3/library/tkinter.html) · [tkcalendar](https://pypi.org/project/tkcalendar/) · [pyttsx3](https://pypi.org/project/pyttsx3/) · [SpeechRecognition](https://pypi.org/project/SpeechRecognition/) · [qrcode](https://pypi.org/project/qrcode/) · [Pillow](https://pypi.org/project/Pillow/)

---

[Abdelrhman Hamed](https://github.com/Abdelrhman2371999) · [LinkedIn](https://www.linkedin.com/in/abdelrhmanhamed/)
