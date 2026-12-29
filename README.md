# Tomato Speaking

[简体中文](README.zh-CN.md)

Tomato Speaking is a desktop app for practising IELTS speaking in your own words. Record an answer, review the transcript and corrections, then generate a model answer based on your own experiences. No Tomato Speaking account is required.

## Download and install

Choose the package for your computer from [Tomato Speaking releases](https://github.com/CoolCoolTomato/TomatoSpeaking/releases).

| Platform | Package |
| --- | --- |
| Mac with Apple silicon | [TomatoSpeaking-0.1.0-macos-arm64.dmg](https://github.com/CoolCoolTomato/TomatoSpeaking/releases/download/v0.1.0/TomatoSpeaking-0.1.0-macos-arm64.dmg) |
| Intel Mac | [TomatoSpeaking-0.1.0-macos-x64.dmg](https://github.com/CoolCoolTomato/TomatoSpeaking/releases/download/v0.1.0/TomatoSpeaking-0.1.0-macos-x64.dmg) |
| Windows x64 | [TomatoSpeaking-0.1.0-windows-x64-setup.exe](https://github.com/CoolCoolTomato/TomatoSpeaking/releases/download/v0.1.0/TomatoSpeaking-0.1.0-windows-x64-setup.exe) |

On macOS, open the disk image and drag Tomato Speaking to Applications. On Windows, open the installer and follow the prompts. The initial packages are preview builds. The macOS installers are signed with Developer ID and notarized by Apple. The Windows installer is unsigned. See the release notes for details.

## Start practising

1. Open the question library. You can import 430 bundled questions covering Parts 1, 2 and 3, add your own, or import JSON or CSV using the templates in the app.
2. Go to **Settings → AI connections**. Simple mode uses your SiliconFlow API key. Advanced mode lets you configure separate services for transcription, language feedback and speech synthesis. Your provider may charge for requests.
3. Open a question, record an answer, then stop and listen. Choose **Analyze** to save the attempt and request a transcript and corrections, or **Cancel** to discard the draft.
4. When a transcript is available, choose **Generate new answer** to create a new model answer. Listen to it for practice, and lock a version you want to keep using. If speech generation fails, you can retry the audio separately.

## Your data

Questions, attempts, model answers and audio are saved on your computer. API keys are stored in the system credential store. When you request AI processing, the app sends the audio or text needed for that task to the provider you configured.

The target band guides the wording of model answers. The app provides language feedback and does not score your IELTS performance or assess pronunciation.
