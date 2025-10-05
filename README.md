# Sam Desktop Assistant 🎤

A voice-controlled desktop assistant built with Python that responds to audio commands to perform various tasks on Windows systems.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Supported Commands](#supported-commands)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [How It Works](#how-it-works)
- [Future Enhancements](#future-enhancements)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🌟 Overview

Sam Desktop Assistant is an intelligent voice-activated assistant designed to make your computer interactions more efficient and hands-free. Using natural language processing and speech recognition, Sam can understand your voice commands and execute various tasks like searching Wikipedia, playing music, opening applications, and much more.

## ✨ Features

Sam Desktop Assistant comes with the following capabilities:

1. **📚 Wikipedia Search** - Search and get summarized information from Wikipedia
2. **🎥 YouTube** - Quickly open YouTube in your browser
3. **🔍 Google** - Launch Google search in your browser
4. **🎵 Music Player** - Play random music from your collection
5. **⏰ Time Announcer** - Get the current time spoken out loud
6. **💬 WhatsApp Launcher** - Open WhatsApp application instantly
7. **👋 Smart Greetings** - Time-based greetings (Morning/Afternoon/Night)
8. **🚪 Voice Exit** - Exit the assistant with a simple voice command

## 🔧 Prerequisites

- **Operating System**: Windows (uses Windows SAPI for text-to-speech)
- **Python Version**: Python 3.6 or higher
- **Microphone**: A working microphone for voice input
- **Internet Connection**: Required for Wikipedia searches and Google Speech Recognition

## 📦 Installation

### Step 1: Clone or Download the Repository

```bash
git clone <repository-url>
cd "Sam Desktop Assistant"
```

### Step 2: Install Required Dependencies

```bash
pip install pywin32
pip install SpeechRecognition
pip install wikipedia
pip install AppOpener
```

Or install all dependencies at once:

```bash
pip install pywin32 SpeechRecognition wikipedia AppOpener
```

### Step 3: Add Music Files (Optional)

Place your `.mp3` music files in the same directory as `Code.py` to enable the music playback feature.

## 🚀 Usage

### Running the Assistant

1. Open a terminal/command prompt
2. Navigate to the project directory
3. Run the script:

```bash
python Code.py
```

### First Interaction

1. Sam will greet you based on the current time
2. Wait for "Listening..." to appear in the console
3. Speak your command clearly into the microphone
4. Sam will recognize and execute your command

### Example Interaction

```
Good Morning!
I am Sam. How may I help you?
Listening...
Recognizing...
User said: wikipedia artificial intelligence
Searching Wikipedia...
According to Wikipedia
[Sam will speak and display the Wikipedia summary]
```

## 🎯 Supported Commands

| Command Phrase | Action | Example |
|----------------|--------|---------|
| `"wikipedia [topic]"` | Searches Wikipedia and reads the summary | "wikipedia python programming" |
| `"youtube"` | Opens YouTube in default browser | "open youtube" |
| `"google"` | Opens Google in default browser | "open google" |
| `"play music"` | Plays a random MP3 file from the directory | "play music" |
| `"time"` | Announces the current time | "what's the time" |
| `"whatsapp"` | Opens WhatsApp application | "open whatsapp" |
| `"exit"` | Closes the assistant | "exit" |

**Note**: Commands are case-insensitive and use partial matching (e.g., "open youtube" will work for the YouTube command).

## 📁 Project Structure

```
Sam Desktop Assistant/
│
├── Code.py                          # Main application file
├── README.md                        # Project documentation
│
└── *.mp3                           # Music files (optional)
    ├── 128-YouRe My Love - Partner 128 Kbps.mp3
    ├── Afghan Jalebi Ya Baba Phantom 128 Kbps.mp3
    ├── Anpanman---BTS(PagalWorlld.Com).mp3
    ├── Despacito(PagalWorld).mp3
    └── Maroon_5_ft_Wiz_Khalifa_-_Payphone_(Jesusful.com).mp3
```

## 📚 Dependencies

| Library | Purpose | Documentation |
|---------|---------|---------------|
| `pywin32` | Windows COM interface for SAPI text-to-speech | [PyWin32 Docs](https://github.com/mhammond/pywin32) |
| `SpeechRecognition` | Convert speech to text using Google API | [SR Docs](https://pypi.org/project/SpeechRecognition/) |
| `wikipedia` | Fetch Wikipedia article summaries | [Wikipedia Docs](https://pypi.org/project/wikipedia/) |
| `webbrowser` | Open URLs in default browser | [Python Docs](https://docs.python.org/3/library/webbrowser.html) |
| `AppOpener` | Launch installed applications | [AppOpener Docs](https://pypi.org/project/AppOpener/) |
| `datetime` | Time-based operations | [Python Docs](https://docs.python.org/3/library/datetime.html) |
| `os` | File system operations | [Python Docs](https://docs.python.org/3/library/os.html) |
| `random` | Random selection for music | [Python Docs](https://docs.python.org/3/library/random.html) |
| `sys` | System-specific operations | [Python Docs](https://docs.python.org/3/library/sys.html) |

## 🔍 How It Works

### Architecture Overview

```
┌─────────────────┐
│  User speaks    │
│   a command     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Microphone     │
│  captures audio │
└────────┬────────┘
         │
         ▼
┌─────────────────────────┐
│  Google Speech API      │
│  converts to text       │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Command Processing     │
│  (if-elif chain)        │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Execute Action         │
│  (Wikipedia, Music,     │
│   Apps, Web, etc.)      │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Text-to-Speech Output  │
│  (Windows SAPI)         │
└─────────────────────────┘
```

### Core Functions

#### 1. `speak(str)`
- Converts text to speech using Windows SAPI voice
- Provides audio feedback to the user

#### 2. `wish_me()`
- Greets user based on time of day
- Introduces Sam and asks for commands

#### 3. `take_command()`
- Listens to microphone input
- Uses Google Speech Recognition API
- Returns recognized text as a string
- Handles recognition errors gracefully

#### 4. Main Loop
- Continuously listens for commands
- Processes commands using string matching
- Executes corresponding actions
- Loops until "exit" command is given

## 🚀 Future Enhancements

Potential features to add:

- [ ] Email sending capabilities
- [ ] Weather information retrieval
- [ ] News headlines reading
- [ ] Calendar and reminder management
- [ ] System controls (volume, brightness, etc.)
- [ ] Custom command training
- [ ] Multi-language support
- [ ] Web scraping for specific information
- [ ] Integration with smart home devices
- [ ] Voice authentication for security
- [ ] Configuration file for customization
- [ ] Logging system for command history

## 🐛 Troubleshooting

### Common Issues and Solutions

**Issue: "No module named 'win32com'"**
- **Solution**: Install pywin32: `pip install pywin32`

**Issue: "Microphone not recognized"**
- **Solution**: Check microphone permissions in Windows settings
- Ensure microphone is set as default recording device

**Issue: "Speech recognition always returns 'None'"**
- **Solution**: Check internet connection (Google API requires internet)
- Speak clearly and louder
- Reduce background noise
- Adjust `r.pause_threshold` value in `take_command()` function

**Issue: "Music not playing"**
- **Solution**: Ensure MP3 files are in the same directory as Code.py
- Update the path in the code if files are in a different location

**Issue: "WhatsApp won't open"**
- **Solution**: Make sure WhatsApp is installed on your system
- Try opening it manually first to ensure it's properly installed

**Issue: "Wikipedia search fails"**
- **Solution**: Check internet connection
- Some topics might not exist or have disambiguation issues

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
5. Push to the branch (`git push origin feature/AmazingFeature`)
6. Open a Pull Request

## 📄 License

This project is open source and available for educational purposes.

---

## 👨‍💻 Author

**Prem**

## 🙏 Acknowledgments

- Google Speech Recognition API for voice-to-text conversion
- Wikipedia API for knowledge retrieval
- Windows SAPI for text-to-speech functionality
- All open-source library contributors

---

**Made with ❤️ and Python**

*Sam Desktop Assistant - Making your computer interactions smarter, one voice command at a time!*
