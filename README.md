# Beat Maker

An interactive web-based drum machine that allows users to create, record, and loop custom beats using various percussion sounds.

## Description

Beat Maker is a JavaScript application created as a Programming Fundamentals final project at Chippewa Valley Technical College. It enables users to trigger drum sounds in real-time, record their beats with precise timing, and play them back in a loop. The application demonstrates fundamental programming concepts including event handling, timing functions, and audio manipulation.

## Features

- **Real-Time Sound Playback**: Trigger percussion sounds instantly with button clicks
- **Beat Recording**: Record your beats with millisecond-precision timing
- **Playback System**: Play back recorded beats exactly as performed
- **Loop Functionality**: Continuously loop your recorded beat
- **Multiple Instruments**: Four distinct percussion sounds to choose from
- **Clear/Reset**: Clear recorded beats and start fresh
- **Recording State Management**: Prevents conflicts between recording and playback states

## Tech Stack

- **HTML5** - Application structure and UI elements
- **CSS3** - Styling and layout
- **JavaScript (Vanilla)** - Core application logic
- **HTML5 Audio API** - Sound playback functionality

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/beatmaker.git
   ```

2. Open `index.html` in your web browser.

No build process or dependencies installation required - pure vanilla JavaScript implementation.

## Usage

### Creating a Beat

1. Click **Start Recording** to begin recording your beat
2. Click the sound buttons to play and record sounds:
   - **Cow Bell** - High-pitched metallic percussion
   - **Rim Shot** - Sharp rim hit sound
   - **Base Drum** - Deep bass drum hit
   - **Snare Drum** - Classic snare sound
3. Click **Stop Recording** when finished

### Playing Your Beat

- Click **Play Beat** to hear your recorded beat once
- Click **Loop Beat** to continuously repeat your beat
- Click **Stop Beat** to stop the looping playback
- Click **Clear Beat** to erase your recording and start over

## Project Structure

```
beatmaker/
├── index.html              # Main application page
├── README.md               # Project documentation
├── css/
│   └── style.css           # Application styles
├── js/
│   └── beatMaker.js        # Core JavaScript logic
└── sounds/
    ├── baseDrum.mp3        # Bass drum sound file
    ├── cowBell.mp3         # Cow bell sound file
    ├── rimShot.mp3         # Rim shot sound file
    └── snare.mp3           # Snare drum sound file
```

## How It Works

The application uses JavaScript timing functions to record and playback beats:

1. **Recording**: When recording starts, the current timestamp is captured. Each button press calculates the time offset from the recording start and stores it in an array for that instrument.

2. **Playback**: During playback, the stored time offsets are used with `setTimeout()` to trigger sounds at the exact moments they were recorded.

3. **Looping**: The `setInterval()` function repeatedly calls the play function at intervals matching the total recording length.

## Key Functions

| Function | Description |
|----------|-------------|
| `startRecord()` | Initiates beat recording session |
| `stopRecord()` | Ends recording and calculates duration |
| `play()` | Plays back the recorded beat once |
| `loopBeat()` | Continuously loops the recorded beat |
| `stopBeat()` | Stops the looping playback |
| `clearBeatPress()` | Resets all recorded data |

## Browser Compatibility

Works in all modern browsers that support the HTML5 Audio API:
- Chrome
- Firefox
- Safari
- Edge

## License

This project is available for educational purposes.

---

*Created by Benjamin Miles - Chippewa Valley Technical College*
*Programming Fundamentals Final Project (May 2017)*
