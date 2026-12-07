---
sidebar_label: 'Samples'
description: "LiveSpeak integration samples — working examples showing how to add real-time voice and lip-sync to MetaPerson 3D avatars in your web application."
---

# LiveSpeak Samples

## Integration Sample

[**LiveSpeak integration sample**](https://metaperson.avatarsdk.com/livespeak/livespeak_integration_sample.html)

This sample shows how to integrate LiveSpeak into a web page via `<iframe>`, configure mode, language and optionally provide a custom avatar model.
The avatar can speak provided text or a generated chatbot response based on the given prompt.

## Microphone Sample

[**Microphone sample**](https://metaperson.avatarsdk.com/livespeak/microphone_sample.html)

This sample shows how to feed a raw microphone stream to LiveSpeak for animating the avatar. It uses the default buffered `raw_stream` behaviour: the avatar starts speaking after the recording is stopped.

## Raw Stream Sample

[**Raw stream sample**](https://metaperson.avatarsdk.com/livespeak/raw_stream_sample.html)

This sample shows [progressive playback](./integration.md#5-progressive-playback-in-raw_stream-mode) in `raw_stream` mode: the avatar starts speaking while the audio is still arriving. It works with two audio sources:

- **Microphone** — press Record and Stop. The audio is sent in 100 ms chunks while you speak, and the avatar repeats it without waiting for Stop. Use headphones, otherwise the avatar hears itself.
- **Audio file** — the file is decoded, converted to mono 16 kHz and streamed in real time.

The page shows the delay from the first `pcm` message to the start of speech, along with an event log.

The sample is also included in the LiveSpeak build next to `index.html` and loads `index.html` from the same folder by default, so it works with a local build without any configuration.