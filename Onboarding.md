# Get started

Welcome to Awa 🪐 Here are the first steps to prepare to add new features, correct bugs, and much more *(is there more?)*.

## Prerequisite

- Add your [GitHub](https://github.com) account to the **Collaborators** of the project (ask @AdrKacz)
- Install [Flutter](https://docs.flutter.dev/get-started/install)
    - Set up your environment for **iOS**, **Android]**, or both
- Get your **AWS credentials** (ask @AdrKacz)
- Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- Install [Node](https://nodejs.org/en/download/)
    - Set up your environment for [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) and [yarn](https://yarnpkg.com/getting-started/install)

## Useful resources

- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Codebook](https://docs.flutter.dev/cookbook)
- [A tour of the Dart language](https://dart.dev/guides/language/language-tour)
- [Flutter Widget of the Week](https://www.youtube.com/playlist?list=PLjxrf2q8roU23XGwz3Km7sQZFTdB996iG)
- [Getting Started with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/index.html)

# Architecture overview

[![](https://mermaid.ink/svg/pako:eNp9U8GOgjAQ_ZWmJ0w0e_ewiUY3a7JriJB4WPZQ6IjNQkvaEmPEf99Ci1R0lwO0b9483kynF5wJCniOD4U4ZUciNYqXCU84Mo-q01yS6ojeilprkIuqKlhGNBMcfTkMeeC3TWsfg75rXQXta3IH71WwhxRFIvsBfR_aCs0OTivwN44GnD5aYxJSomAQ6pEd5EwZh0G_mDxywjotmDoG7vvPfxb7aEgf0HAzoNSIZl1z2hbe6jqpD1KmlCy6WGA3CtntBM1mr6iJtlEzMKO6qoTUN6rbe_47h07d9jmOQ7TmtBKM90QTu2v2k3ibax3EkuU5yGYoqUs3wdktiF7QJyhFcvBp4caSdkCoYewl09AVs0qD1ZmTUqyWfmPbhUu1Q9IaaNoCmt7SiGRtNEMljTXXH5K1YIrwZ6YZH_JI1Od22eO56dV9opMyQ3WXfoPtcT5eF6s0MtRxn6ovmfrrB34V1iGe4hJkSRg11_jSIgnWRyghwXOz5FBrSYoEJ_xqqHVFiYY1ZVpIPD-QQsEUk1qL6MwzPNeyhp60YsRMeelY118pf1z4)](https://mermaid.live/edit#pako:eNp9U8GOgjAQ_ZWmJ0w0e_ewiUY3a7JriJB4WPZQ6IjNQkvaEmPEf99Ci1R0lwO0b9483kynF5wJCniOD4U4ZUciNYqXCU84Mo-q01yS6ojeilprkIuqKlhGNBMcfTkMeeC3TWsfg75rXQXta3IH71WwhxRFIvsBfR_aCs0OTivwN44GnD5aYxJSomAQ6pEd5EwZh0G_mDxywjotmDoG7vvPfxb7aEgf0HAzoNSIZl1z2hbe6jqpD1KmlCy6WGA3CtntBM1mr6iJtlEzMKO6qoTUN6rbe_47h07d9jmOQ7TmtBKM90QTu2v2k3ibax3EkuU5yGYoqUs3wdktiF7QJyhFcvBp4caSdkCoYewl09AVs0qD1ZmTUqyWfmPbhUu1Q9IaaNoCmt7SiGRtNEMljTXXH5K1YIrwZ6YZH_JI1Od22eO56dV9opMyQ3WXfoPtcT5eF6s0MtRxn6ovmfrrB34V1iGe4hJkSRg11_jSIgnWRyghwXOz5FBrSYoEJ_xqqHVFiYY1ZVpIPD-QQsEUk1qL6MwzPNeyhp60YsRMeelY118pf1z4)

# Warm-up tasks

> If a solution is not up to date anymore, please update it.

## Overwrite sent message

Update the *Flutter application* so its only sends the message `'Hello, World!'` in a conversation.

<details><summary>Solution</summary>

```dart
// chat-application/lib/message.dart
// ...
String messageEncode(types.PartialText partialText) {
  final String author = User().id;
  final int createdAt = DateTime.now().millisecondsSinceEpoch;
  final String id = randomString();
  final String text = 'Hello, World!';

  return '$author::$createdAt::$id::$text';
}
// ...
```

</details>


## Overwrite received message

## Update condition to ban an user

## Update notifications on change group

## Update notifications on next message


