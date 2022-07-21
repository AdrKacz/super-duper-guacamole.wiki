# Get started

Welcome to Awa 🪐 Here are the first steps to prepare to add new features, correct bugs, and much more *(is there more?)*.

## Prerequisite

- Add your [GitHub](https://github.com) account to the **Collaborators** of the project (ask [@AdrKacz](https://github.com/AdrKacz))
- Install [Flutter](https://docs.flutter.dev/get-started/install)
    - Set up your environment for **iOS**, **Android**, or both
- Get your **AWS credentials** (ask [@AdrKacz](https://github.com/AdrKacz))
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

Here are several tasks that will help you understand and get your hands on the project. Don't rush into the solutions. You can solve each problem with a few lines of code.

## Overwrite messages sent

Update the *Flutter application* so it only sends the text message `'Hello, World!'` in a conversation.

<details><summary>Solution</summary>

```dart
// chat-application/lib/widgets/chat/main.dart
// ...
  void sendMessage(types.PartialText partialText) {
    final Map<String, dynamic> jsonPartialText = partialText.toJson();
    jsonPartialText['text'] = 'Hello, World!';
    types.PartialText.fromJson(jsonPartialText);

    final String encodedMessage = messageEncode(partialText);
    final types.Message? message =
        messageDecode(encodedMessage, types.Status.sending);
    if (message != null) {
      insertMessage(message);
      setState(() {});
      _webSocketConnection.textmessage(encodedMessage);
    }
  }
// ...
```

</details>


## Overwrite messages received

Update the *AWS Backend* so it only sends the text message `'Hello, World!'` in a conversation.

<details><summary>Solution</summary>

```js
// chat-backend/actions/textmessage/app.js
// ...
exports.handler = async (event) => {
  // ...
  let message = body.message
  if (id === undefined || groupid === undefined || message === undefined) {
    throw new Error('id, groupid, and message must be defined')
  }
  const messageData = message.split('::')

  const author = messageData[0];
  const createdAt = messageData[1];
  const id = messageData[2];
  const text = 'Hello, World!'

  message = [author, createdAt, id, text].join('::')
  // ...
}
// ...
```

</details>


## Update condition to ban a user

For now, you'll need at least **2** users to agree to ban another user. You have to reduce this number to **1**.

<details><summary>Solution</summary>

```sh
cd chat-backend
yarn deploy --config-env <your-config-env> --guided
# ...
        Parameter ConfirmationRequired [2]: 1
# ...
        PutFirebaseTokenFunction may not have authorization defined, Is this okay? [y/N]: y # Not related to this task
# ...
Previewing CloudFormation changeset before deployment
======================================================
Deploy this changeset? [y/N]: y
# ...
```

</details>

## Update notifications on change group

Update the notification you receive when you get a new group. The new notification should have the title `'Hello'` and the body `'World!'`.

<details><summary>Solution</summary>

```js
// chat-backend/switchgroup/app.js
// ...
async function addUserToGroup (user, newGroup) {
  // ...
  const publishEarlyUsersSendNotificationCommand = new PublishCommand({
    TopicArn: SEND_NOTIFICATION_TOPIC_ARN,
    Message: JSON.stringify({
      users: earlyUsers,
      notification: {
        title: 'Hello',
        body: 'World!'
      }
    })
  })
  // ...
}
// ...
```

</details>

## Update notifications on a text message

Update the notification you receive when you get a new text message. You have to replace the body with the content of the text message

<details><summary>Solution</summary>

```js
// chat-backend/actions/textmessage/app.js
// ...
exports.handler = async (event) => {
  // ...
  const message = body.message
  if (id === undefined || groupid === undefined || message === undefined) {
    throw new Error('id, groupid, and message must be defined')
  }
  const messageData = message.split('::')

  const author = messageData[0];
  const createdAt = messageData[1];
  const id = messageData[2];
  const text = messageData[3].slice(3).join('::')
  // ...
  const publishSendNotificationCommand = new PublishCommand({
    TopicArn: SEND_NOTIFICATION_TOPIC_ARN,
    Message: JSON.stringify({
      topic: `group-${groupid}`,
      notification: {
        title: 'Les gens parlent 🎉',
        body: text
      }
    })
  })
}
// ...
```

</details>


