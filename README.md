# Learn German - Flashcard Application

A simple and effective flashcard application for learning German vocabulary using the official Goethe Institute A1 and A2 word lists.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Usage](#usage)
6. [File Structure](#file-structure)
7. [Vocabulary Details](#vocabulary-details)
8. [Customization](#customization)
9. [Troubleshooting](#troubleshooting)
10. [License](#license)

---

## Overview

This application helps you learn German vocabulary through interactive flashcards. It includes 919 words from the official Goethe Institute elementary German word lists (A1 and A2 levels).

Two versions are available:

- **GUI Version** (`flashcard_app_gui.py`): A graphical interface with buttons and visual feedback
- **Terminal Version** (`flashcard_app.py`): A command-line interface for systems without graphical support

---

## Features

### Core Features

- 919 German vocabulary words from Goethe Institute A1 and A2 levels
- Multiple study modes (all words, random 10, random 20)
- Real-time progress tracking
- Session statistics with accuracy percentage
- Case-insensitive answer checking

### GUI Version Features

- Clean blue and orange color scheme
- Visual feedback for correct/incorrect answers
- Keyboard support (press Enter to submit answers)
- Session completion screen with detailed statistics

### Terminal Version Features

- Works on any system with Python
- Lightweight and fast
- Skip functionality for unknown words
- Clear screen between sessions

---

## Requirements

### System Requirements

- Python 3.6 or higher
- Operating System: Windows, macOS, or Linux

### Dependencies

**No external dependencies required.**

Both versions use only Python standard library modules:

- `csv` - For reading vocabulary data
- `random` - For shuffling words
- `tkinter` - For GUI (included with Python)
- `os` - For terminal operations

---

## Installation

### Step 1: Download Files

Download the following files to the same folder:

1. `flashcard_app_gui.py` - GUI version (recommended)
2. `flashcard_app.py` - Terminal version
3. `goethe_a1_a2_vocabulary.csv` - Vocabulary data

### Step 2: Verify Python Installation

Open a terminal or command prompt and run:

```bash
python --version
```

or

```bash
python3 --version
```

You should see Python 3.6 or higher.

### Step 3: Run the Application

Navigate to the folder containing the files and run:

**GUI Version (Recommended):**

```bash
python flashcard_app_gui.py
```

**Terminal Version:**

```bash
python flashcard_app.py
```

Note: On some systems, you may need to use `python3` instead of `python`.

---

## Usage

### GUI Version

1. **Main Menu**: Choose a study mode:
   - Study All Words - Practice all 919 words
   - Random 10 Words - Quick practice session
   - Random 20 Words - Medium practice session
   - View Statistics - See current session stats
   - Exit - Close the application

2. **Flashcard Screen**:
   - Read the German word displayed
   - Type the English translation in the input field
   - Press Enter or click "Check Answer" to submit
   - View feedback (correct/incorrect)
   - Click "Next" to continue or "Skip" to skip

3. **Session Complete**:
   - View your final statistics
   - Choose to study again or return to main menu

### Terminal Version

1. Select an option from the menu (1-4)
2. Read the German word
3. Type the English translation
4. Press Enter to submit
5. Special commands:
   - Type `quit` to exit the session
   - Type `skip` to skip the current word

---

## File Structure

```
learn-german/
    flashcard_app_gui.py        Main application (GUI version)
    flashcard_app.py            Main application (Terminal version)
    goethe_a1_a2_vocabulary.csv Vocabulary database (919 words)
    README.md                   This documentation file
```

### File Descriptions

| File | Size | Description |
|------|------|-------------|
| `flashcard_app_gui.py` | ~15 KB | Graphical flashcard application |
| `flashcard_app.py` | ~4 KB | Command-line flashcard application |
| `goethe_a1_a2_vocabulary.csv` | ~22 KB | Vocabulary data (919 words) |

---

## Vocabulary Details

### Source

The vocabulary is sourced from official Goethe Institute word lists:

- **A1 Level**: Start Deutsch 1 (approximately 650 words)
- **A2 Level**: Goethe-Zertifikat A2 (approximately 270 words)
- **Total**: 919 unique words

### CSV Format

The vocabulary file uses the following format:

```csv
German,English,Level
das Haus,the house,A1
gehen,to go,A1
schon,beautiful,A2
```

### Word Types Included

- Nouns (with articles: der, die, das)
- Verbs (infinitive form)
- Adjectives
- Adverbs
- Prepositions
- Common phrases

---

## Customization

### Changing Colors (GUI Version)

Edit the following lines in `flashcard_app_gui.py`:

```python
self.text_color = '#ff6b35'     # Orange text
self.bg_color = '#1e3a8a'       # Blue background
```

Use any valid hex color code.

### Changing Window Size

Edit this line in `flashcard_app_gui.py`:

```python
self.root.geometry("800x600")   # Width x Height in pixels
```

### Adding Custom Vocabulary

Add new entries to `goethe_a1_a2_vocabulary.csv`:

```csv
German,English,Level
your_german_word,your_english_translation,A1
```

Guidelines:

- Include articles (der/die/das) for nouns
- Use infinitive form for verbs
- Maintain UTF-8 encoding for special characters

---

## Troubleshooting

### Problem: "No module named tkinter"

**Cause**: tkinter is not installed (rare on most Python installations)

**Solution**:

- Ubuntu/Debian: `sudo apt-get install python3-tk`
- Fedora: `sudo dnf install python3-tkinter`
- macOS: tkinter is included with Python
- Windows: tkinter is included with Python

### Problem: "File not found" error

**Cause**: The CSV file is not in the same folder as the Python file

**Solution**: Ensure all files are in the same directory:

```
your_folder/
    flashcard_app_gui.py
    goethe_a1_a2_vocabulary.csv
```

### Problem: Characters display incorrectly

**Cause**: Encoding issue with special German characters

**Solution**: Ensure your terminal/system supports UTF-8 encoding

### Problem: Window does not appear (GUI version)

**Cause**: Display server not available (common on headless systems)

**Solution**: Use the terminal version instead:

```bash
python flashcard_app.py
```

---

## Technical Details

### Code Structure

Both versions follow a similar structure:

1. **Imports Section**: Required Python modules
2. **Main Class**: Handles all application logic
3. **Initialization**: Sets up the application
4. **Vocabulary Loading**: Reads CSV data
5. **Study Mode**: Manages flashcard sessions
6. **Statistics**: Tracks user progress
7. **Entry Point**: Starts the application

### Key Methods

| Method | Description |
|--------|-------------|
| `__init__` | Initialize the application |
| `load_vocabulary` | Load words from CSV file |
| `start_session` | Begin a study session |
| `show_flashcard` | Display current flashcard |
| `check_answer` | Validate user input |
| `show_stats` | Display statistics |

---

## Version History

### Version 1.0 (Current)

- Initial release
- 919 words from Goethe A1 and A2
- GUI and terminal versions
- Basic statistics tracking
- No external dependencies

---

## Learning Tips

1. **Start Small**: Begin with Random 10 Words sessions
2. **Be Consistent**: Practice daily for best results
3. **Don't Skip**: Try to answer even if unsure - mistakes help learning
4. **Track Progress**: Monitor your accuracy percentage over time
5. **Review Errors**: Pay attention to incorrect answers

### Suggested Study Schedule

- Week 1-2: Random 10 words daily
- Week 3-4: Random 20 words daily
- Week 5+: Study all words, aim for 80%+ accuracy

---

## License

This project is provided for educational purposes.

Vocabulary sourced from official Goethe Institute word lists.

---

## Acknowledgments

- Goethe Institute for the official A1 and A2 vocabulary lists
- Python tkinter for the GUI framework

---

## Contact

For questions or issues, refer to the troubleshooting section above.

---

*Viel Erfolg beim Lernen!* (Good luck learning!)
# Learn-german-with-blue
