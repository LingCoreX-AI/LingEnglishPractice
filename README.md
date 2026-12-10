# LingEnglishPractice · Android 离线英语跟读

简体中文 | [English](README.en.md)

在 Android 手机上练习英文短句和单词。应用可在设备端用 LingTTS 合成示范，并对录音评分。

## 下载

Demo 当前版本为 **0.2.3 Preview**，评分 SDK 版本为 **0.2.2 Preview**。适用于 Android 6.0（API 23）及以上，支持 `arm64-v8a` 和 `x86_64`。

| 下载 | 用途 |
| --- | --- |
| [Demo APK](https://github.com/LingCoreX-AI/LingEnglishPractice/releases/download/v0.2.3-preview/english-practice-demo-0.2.3-preview.apk) | 安装后直接体验离线示范和评分 |
| [Android SDK（AAR）](https://github.com/LingCoreX-AI/LingEnglishPractice/releases/download/v0.2.2-preview/english-practice-sdk-0.2.2-preview.aar) | 在自己的 Android 应用中接入 |

[查看 Demo 发布说明和 SHA-256 校验文件](https://github.com/LingCoreX-AI/LingEnglishPractice/releases/tag/v0.2.3-preview)

## 手机上体验

1. 安装 APK，打开「英语跟读评估版」。
2. 选择内置例句，或从下拉菜单输入英文短句或单词。点「听示范」，应用会在本地播放 LingTTS 示范。默认例句还可点「用示例评分」。
3. 点「开始录音」，允许麦克风访问。读完后点「结束录音并评分」，即可查看分数，按音节回听。

短句显示总分、发音准确度、流利度和韵律。单词显示发音准确度和音节反馈。

## 接入 Android SDK

将 AAR 放入应用模块的 `libs/`，然后在模块的 `build.gradle` 中加入以下依赖。

```groovy
dependencies {
    implementation files('libs/english-practice-sdk-0.2.2-preview.aar')
}
```

在后台线程创建并复用 `EnglishScorer`，传入应用的 `AssetManager`。调用 `prepare(text)` 准备英文短句或单词，再调用 `score(prompt, pcm)` 评分。音频使用 **16 kHz、单声道、16 位有符号 PCM** 的 `short[]`，每次最长 **13 秒**。使用完毕后调用 `close()`。

调用方可通过 `Result.status` 判断是否得到分数。评估版限制部分词汇。遇到受限词汇时，可捕获 `EnglishScorer.PreviewWordLockedException`，并通过 `getMessage()` 显示提示。

## 使用条款与联系

本评估版仅供评估，不得商用。[评估版使用说明](LICENSE.md) · [联系 LingCoreX](mailto:service@lingcorex.cn)
