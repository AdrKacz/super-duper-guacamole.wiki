# Get started

Welcome to Awa 🪐 Here are the first steps to prepare to add new features, correct bugs, and much more *(is there more?)*.

## Prerequisite

- Add your [GitHub](https://github.com) account to the **Collaborators** of the project (ask [@AdrKacz](https://github.com/AdrKacz))
- Install [Flutter](https://docs.flutter.dev/get-started/install)
    - Follow these instructions on [Medium](https://levelup.gitconnected.com/how-to-install-flutter-on-macos-6e65dc592449) if you have troubles with Flutter installation guide.
    - Set up your environment for **iOS**, **Android**, or both
- Get your **AWS credentials** (ask [@AdrKacz](https://github.com/AdrKacz))
- Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- Install [Node](https://nodejs.org/en/download/)
    - Set up your environment for [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) and [yarn](https://yarnpkg.com/getting-started/install)
- Install the [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-mac.html)

## Useful resources

- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Codebook](https://docs.flutter.dev/cookbook)
- [A tour of the Dart language](https://dart.dev/guides/language/language-tour)
- [Flutter Widget of the Week](https://www.youtube.com/playlist?list=PLjxrf2q8roU23XGwz3Km7sQZFTdB996iG)
- [Getting Started with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/index.html)

# Architecture overview

[![](https://mermaid.ink/svg/pako:eNp9U8GOgjAQ_ZWmJ0w0e_ewiUY3a7JriJB4WPZQ6IjNQkvaEmPEf99Ci1R0lwO0b9483kynF5wJCniOD4U4ZUciNYqXCU84Mo-q01yS6ojeilprkIuqKlhGNBMcfTkMeeC3TWsfg75rXQXta3IH71WwhxRFIvsBfR_aCs0OTivwN44GnD5aYxJSomAQ6pEd5EwZh0G_mDxywjotmDoG7vvPfxb7aEgf0HAzoNSIZl1z2hbe6jqpD1KmlCy6WGA3CtntBM1mr6iJtlEzMKO6qoTUN6rbe_47h07d9jmOQ7TmtBKM90QTu2v2k3ibax3EkuU5yGYoqUs3wdktiF7QJyhFcvBp4caSdkCoYewl09AVs0qD1ZmTUqyWfmPbhUu1Q9IaaNoCmt7SiGRtNEMljTXXH5K1YIrwZ6YZH_JI1Od22eO56dV9opMyQ3WXfoPtcT5eF6s0MtRxn6ovmfrrB34V1iGe4hJkSRg11_jSIgnWRyghwXOz5FBrSYoEJ_xqqHVFiYY1ZVpIPD-QQsEUk1qL6MwzPNeyhp60YsRMeelY118pf1z4)](https://mermaid.live/edit#pako:eNp9U8GOgjAQ_ZWmJ0w0e_ewiUY3a7JriJB4WPZQ6IjNQkvaEmPEf99Ci1R0lwO0b9483kynF5wJCniOD4U4ZUciNYqXCU84Mo-q01yS6ojeilprkIuqKlhGNBMcfTkMeeC3TWsfg75rXQXta3IH71WwhxRFIvsBfR_aCs0OTivwN44GnD5aYxJSomAQ6pEd5EwZh0G_mDxywjotmDoG7vvPfxb7aEgf0HAzoNSIZl1z2hbe6jqpD1KmlCy6WGA3CtntBM1mr6iJtlEzMKO6qoTUN6rbe_47h07d9jmOQ7TmtBKM90QTu2v2k3ibax3EkuU5yGYoqUs3wdktiF7QJyhFcvBp4caSdkCoYewl09AVs0qD1ZmTUqyWfmPbhUu1Q9IaaNoCmt7SiGRtNEMljTXXH5K1YIrwZ6YZH_JI1Od22eO56dV9opMyQ3WXfoPtcT5eF6s0MtRxn6ovmfrrB34V1iGe4hJkSRg11_jSIgnWRyghwXOz5FBrSYoEJ_xqqHVFiYY1ZVpIPD-QQsEUk1qL6MwzPNeyhp60YsRMeelY118pf1z4)

# Quick note on security

1. Don't share the link to connect to the [AWS Console](https://signin.aws.amazon.com/)
2. Don't use a simple password for your user
3. Do activate MFA for your user
  1. Go to [IAM](https://console.aws.amazon.com/iamv2/)
  2. Select **Add MFA** and follow the instruction
4. If you think you leak your credentials at any point, don't wait. Ask for help and revoke your account.

# Set-up your environment

1. Clone the repository to your local machine

```sh
git clone https://github.com/AdrKacz/super-duper-guacamole.git
cd super-duper-guacamole
```

2. Create your development environment in AWS

> For simplicity, please replace `name-of-your-development-environment` and `name-of-your-stack` with `dev-[your-name]`

```sh
cd chat-backend
yarn run deploy --config-env name-of-your-development-environment --guided
# ...
        Stack Name [sam-app]: name-of-your-stack # for simplicity, prefer to use the dev-[your-name] if possible
        AWS Region [us-east-1]: eu-west-3
# You can select the default for almost all the parameters. You will be able to edit them at any moment with the same command
        Confirm changes before deploy [y/N]: y # Don't forget to overwrite this parameter
# ...
        PutFirebaseTokenFunction may not have authorization defined, Is this okay? [y/N]: y # Don't forget to overwrite this parameter
# ...
# Take time to review all the resources AWS SAM will create for you. Then, imagine you had to make them yourself.
Previewing CloudFormation changeset before deployment
======================================================
Deploy this changeset? [y/N]: y
# ...
# AWS SAM will create your environment
Outputs
# ...
Key                 WebSocketURI                                                                                                                                    
Description         The WSS Protocol URI to connect to                                                                                                              
Value               your-web-socket-uri                                                                                

Key                 HttpURI                                                                                                                                         
Description         The HTTPS API URI to connect to                                                                                                                 
Value               your-http-uri  
```

> You only have to use `--guided` once. Simply run `yarn run deploy --config-env name-of-your-development-environment`.

> If you encounter errors related to S3 bucket missing, you can add the option `--resolve-s3`

> If you encounter errors related to `[CAPABILITY_IAM]`, you can add the option `--capabilities CAPABILITY_IAM`

> You can edit the configuration in `samconfig.toml` under `name-of-your-development-environment` or with `--guided`.

3. Open `.vscode/launch.json` and create your development build config. *You will use this config to build your application on an emulator or device.*

```
// ...
  "configurations": [
    // ...
    {
            "name": "awachat (your-stack-name)",
            "cwd": "chat-application",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "toolArgs": [
                "--dart-define",
                "WEBSOCKET_ENDPOINT=your-web-socket-uri",
                "--dart-define",
                "NOTIFICATION_HTTP_ENDPOINT=your-http-uri"
            ]
        },
  ]
// ...
```

4. Open a device to run your application *(you can skip this step if you plug your physical device into your computer and plan to use it for debugging)*
  1. Open `Flutter: Select Device`
    1. Click on the tab next to `Dart DevTools` in the bottom right corner of your screen
    2. Or, enter `Ctrl/Command + Shift + P` and type `Flutter: Select Device`
  2. Select a device from the list *(you can emulate multiple devices)*

5. Open the **Run and Debug** panel (`Ctrl/Command + Shift + D`) on the left bar, select your build (it should be "awachat (your-stack-name)") for the dropdown menu at the top of the screen, and click the green arrow to start to build (it will build on the device written on the bottom left of your screen)

> If you have multiple devices, redo this step as often as necessary. For example, to change the selected device, redo *Step 4*.

You should now be able to use the app on the emulator or your device and see the logs in real-time in the **Debug Console** tab (`Ctrl/Command + Shift + Y`) 🎉

## I forgot to note my `WebSocketURI` and my `HttpURI`

No worries 😉 

1. Connect to the [AWS console](https://signin.aws.amazon.com/)

2. Go to **Stacks** in [CloudFormation](https://console.aws.amazon.com/cloudformation/).

*Don't forget to select the correct region on the top right corner of your screen*

3. Select your stack. It should have the value of the parameter `Stack Name` you wrote.

4. Go to the **Outputs** tabs. You should see the missing `URI`'s.

## I'm done! How do I delete everything I created?

```
sam delete --stack-name name-of-your-stack
        Are you sure you want to delete the stack name-of-your-stack in the region eu-west-3 ? [y/N]: y
        Are you sure you want to delete the folder name-of-your-stack in S3 which contains the artifacts? [y/N]: y
# ...
```

# A tour of the codebase

## [`chat-application`](../../tree/main/chat-application)

## [`chat-backend`](../../tree/main/chat-application)

# Warm-up tasks

> If a solution is not up to date anymore, please update it.

```sh
aws cloudformation delete-stack --stack-name name-of-your-stack
```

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


