# Audify Plus

Record, play and Opus-encode audio from Node.js without compiling anything.

This is [Audify](https://github.com/almoghamdani/audify) with its native binaries shipped inside the package. I made it because native audio modules are hard to use in a VS Code extension, where you can't ask people to install a compiler. It was built for VoiceHype, my voice-to-prompt tool for developers.

```bash
npm install @voicehype/audify-plus
```

| System | Architectures |
| :-- | :-- |
| Windows | x64, ia32 |
| macOS | x64, arm64 |
| Linux | x64, arm64, arm |

## Encode and decode Opus

```javascript
const { OpusEncoder, OpusDecoder, OpusApplication } = require("@voicehype/audify-plus");

const encoder = new OpusEncoder(48000, 2, OpusApplication.OPUS_APPLICATION_AUDIO);
const decoder = new OpusDecoder(48000, 2);

const frameSize = 1920;                     // 40 ms at 48 kHz
const pcm = Buffer.alloc(frameSize * 2 * 2); // 2 channels, 2 bytes per sample

const packet = encoder.encode(pcm, frameSize);
const decoded = decoder.decode(packet, frameSize);
```

## Hear your microphone live

Wear headphones for this one, or it will feed back.

```javascript
const { RtAudio, RtAudioFormat } = require("@voicehype/audify-plus");

const audio = new RtAudio();

audio.openStream(
  { deviceId: audio.getDefaultOutputDevice(), nChannels: 1, firstChannel: 0 },
  { deviceId: audio.getDefaultInputDevice(), nChannels: 1, firstChannel: 0 },
  RtAudioFormat.RTAUDIO_SINT16,
  48000,                        // sample rate
  1920,                         // samples per frame, 40 ms
  "MyStream",
  (pcm) => audio.write(pcm),    // called with every recorded frame
  null                          // called after each played frame
);

audio.start();
```

To record only, pass `null` as the output. Call `audio.stop()` and `audio.closeStream()` when you're done.

## API at a glance

| Class | Methods |
| :-- | :-- |
| `OpusEncoder` | `encode`, `encodeFloat`, and the `bitrate` property |
| `OpusDecoder` | `decode`, `decodeFloat` |
| `RtAudio` | `getDevices`, `getDefaultInputDevice`, `getDefaultOutputDevice`, `openStream`, `start`, `stop`, `write`, `closeStream` |

`new RtAudio()` picks the system's audio API. To choose one yourself, pass a value such as `RtAudioApi.WINDOWS_WASAPI`, `RtAudioApi.MACOSX_CORE`, `RtAudioApi.LINUX_ALSA` or `RtAudioApi.LINUX_PULSE`.

Every method and option is documented in [index.d.ts](index.d.ts).

## Credits

The audio engine is the work of [Almog Hamdani's Audify](https://github.com/almoghamdani/audify), built on [Opus](https://opus-codec.org/) and [RtAudio](https://github.com/thestk/rtaudio). Audify Plus adds the bundled binaries and the direct loading.

MIT licensed, like the original. See [LICENSE](LICENSE).
