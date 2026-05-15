# 🎧 Focus Sound Mixer

A beautiful, browser-based ambient sound mixer to boost your productivity and focus.

## Features

- **12 Ambient Sounds**: Rain, Thunder, Wind, Forest, Ocean, Fireplace, Coffee Shop, White Noise, Pink Noise, Brown Noise, Stream, Night
- **Individual Volume Controls**: Fine-tune each sound layer
- **Quick Presets**: Deep Focus, Rainy Day, Coffee Shop, Nature Walk, Night Calm
- **Focus Timer**: Built-in Pomodoro-style timer (15, 25, 45, 60 min)
- **Session Timer**: Tracks your total session time
- **100% Client-Side**: All sounds generated with Web Audio API — no external files needed
- **Responsive Design**: Works on desktop and mobile

## How It Works

All sounds are procedurally generated using the Web Audio API:
- **White Noise**: Full-spectrum random noise
- **Pink Noise**: Warm, balanced spectrum (1/f)
- **Brown Noise**: Deep, rumbling low-frequency noise
- **Colored Noise**: Shaped with bandpass/lowpass/highpass filters for rain, wind, etc.
- **Ocean Waves**: Brown noise with LFO modulation for wave-like patterns

## Usage

1. Click any sound card to toggle it on/off
2. Adjust individual volume sliders
3. Use Quick Presets for instant soundscapes
4. Set a Focus Timer for Pomodoro sessions
5. Master volume and play/pause controls at the top

## Live Demo

Open `index.html` in any modern browser — no server needed!

## Tech Stack

- Pure HTML5 + CSS3 + Vanilla JavaScript
- Web Audio API for sound synthesis
- Zero dependencies

## License

MIT
