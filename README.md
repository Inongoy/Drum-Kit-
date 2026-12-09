# Drum-Kit

A drum kit you play with your keyboard. Press a key and the matching drum sound plays.

Live site: https://inongoy.github.io/Drum-Kit-/

## Why I built it
I wanted to learn how to play audio and respond to keyboard events in JavaScript, and how to use CSS transitions for visual feedback.

## Features
- Nine sounds mapped to the keys A, S, D, F, G, H, J, K and L.
- The pad lights up while its sound plays.
- Pressing a key again restarts the sound, so you can play fast.

| Key | Sound | Key | Sound | Key | Sound |
| --- | --- | --- | --- | --- | --- |
| A | clap | D | kick | G | boom |
| S | hihat | F | openhat | H | ride |
| J | snare | K | tom | L | tink |

## Built with
HTML, CSS and JavaScript. The script is inline in `index.html`. The sounds are `.wav` files in `sounds/`.

## Running it
```bash
git clone https://github.com/Inongoy/Drum-Kit-.git
cd Drum-Kit-
```

Open `index.html` in your browser and press the keys.

## Known issues
- Keyboard only. Clicking or tapping the pads does not play a sound. My old README said it did, but the code only listens for key presses.
- It uses `keyCode`, which is deprecated.

## Project structure
```
index.html        layout and script
Assets/style.css  styles
sounds/           drum sound files
background.jpg    background image
```
