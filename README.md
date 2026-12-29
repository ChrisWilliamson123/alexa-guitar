# alexa-guitar

An Alexa skill ("Guitar for Alexa") that plays a metronome at a requested tempo, for practising guitar.

## Usage

- "Alexa, open Guitar for Alexa"
- "Start a metronome at 80 beats per minute" (30 to 250 BPM)
- Pause, resume, stop and help are supported.

## How it works

The skill is an AWS Lambda handler written in Node.js with `ask-sdk`.

| File | Purpose |
| --- | --- |
| `index.js` | Lambda entry point. Launch, metronome, help and cancel/stop handlers. |
| `audioHandlers.js` | AudioPlayer event, pause and resume handlers. |

The metronome streams a pre-rendered 4/4 click track from S3, named `<bpm>-4_4.mp3`. The `click-tracks` folder is git-ignored.

## Development

```sh
npm install
npm run bst   # proxy the Lambda locally with Bespoken
```

There are no tests yet.

## Known limitations

- Resume always restarts the 110 BPM track instead of the one that was playing.
- The BPM slot value is not validated against the 30 to 250 range in code.
