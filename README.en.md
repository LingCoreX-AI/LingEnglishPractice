# LingEnglishPractice · Offline English speaking practice for Android

[简体中文](README.md) | English

Practice English sentences and individual words on Android. The app prepares each exercise and scores it on the device. Recordings do not need to be uploaded.

## Downloads

The current version is **0.2.2 Preview**. It supports Android 6.0 (API 23) and above on `arm64-v8a` and `x86_64`.

| Download | Use |
| --- | --- |
| [Demo APK](https://github.com/LingCoreX-AI/LingEnglishPractice/releases/download/v0.2.2-preview/english-practice-demo-0.2.2-preview.apk) | Install the app to try it on your device |
| [Android SDK (AAR)](https://github.com/LingCoreX-AI/LingEnglishPractice/releases/download/v0.2.2-preview/english-practice-sdk-0.2.2-preview.aar) | Integrate pronunciation assessment into your app |

[Release notes and SHA-256 checksums](https://github.com/LingCoreX-AI/LingEnglishPractice/releases/tag/v0.2.2-preview)

## Try the demo

1. Install the APK and open **英语跟读评估版**. The demo interface is in Simplified Chinese.
2. Tap **用示例评分** to score the included recording. You can also choose a preset or enter your own English sentence or word from the drop-down menu.
3. Tap **开始录音** and allow microphone access. When you finish reading, tap **结束录音并评分** to see your scores and replay individual syllables.

Sentences receive overall, pronunciation, fluency and prosody scores. Individual words receive a pronunciation score and syllable feedback.

## Integrate the SDK

Place the AAR in your app module's `libs/` directory and add the following dependency to the module's `build.gradle`.

```groovy
dependencies {
    implementation files('libs/english-practice-sdk-0.2.2-preview.aar')
}
```

Create and reuse an `EnglishScorer` on a background thread with your app's `AssetManager`. Call `prepare(text)` with an English sentence or word, then call `score(prompt, pcm)`. Pass audio as a `short[]` of **16 kHz, mono, signed 16-bit PCM**, up to **13 seconds** per recording. Call `close()` when finished.

Use `Result.status` to check whether a score is available. Some words are restricted in the Preview. Catch `EnglishScorer.PreviewWordLockedException` and display the message from `getMessage()`.

## Terms and contact

The Preview is for evaluation only. Commercial use is not permitted. [Preview terms](LICENSE.md) · [Contact LingCoreX](mailto:service@lingcorex.cn)
