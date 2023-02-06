# Get started

Welcome to Awa 🪐 Here are the first steps to prepare to add new features, correct bugs, and much more *(is there more?)*.

## Prerequisite

- Add your [GitHub](https://github.com) account to the **Collaborators** of the project (ask [@AdrKacz](https://github.com/AdrKacz))
- Install [Flutter](https://docs.flutter.dev/get-started/install)
    - Follow these instructions on [Medium](https://levelup.gitconnected.com/how-to-install-flutter-on-macos-6e65dc592449) if you have troubles with Flutter installation guide.
    - Set up your environment for **iOS**, **Android**, or both
- Open your AWS Account and get your **AWS credentials** for the command line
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

# Setup your environment

1. Clone the repository to your local machine

```sh
git clone https://github.com/AdrKacz/super-duper-guacamole.git
cd super-duper-guacamole
```

2. Deploy your development environment in AWS in Paris (`eu-west-3`)

> For simplicity, please replace `name-of-your-development-environment` and `name-of-your-stack` with `dev-[your-name]`

```sh
cd chat-backend
yarn install:all
yarn deploy:force dev-<YOUR NAME> --guided
yarn run deploy --config-env name-of-your-development-environment --guided
# ...
        Stack Name [sam-app]: dev-<YOUR NAME>
        AWS Region [us-east-1]: eu-west-3
# ... 
```

> You can edit your configuration in `samconfig.toml` under `dev-<YOUR NAME> ` or with `--guided` in the command line.

3. Open `.vscode/launch.json` and create your development build configuration. *You will use this configuration to build your application on an emulator or on your device.*

```
// ...
  "configurations": [
    // ...
    {
            "name": "awachat (dev-<YOUR NAME>)",
            "cwd": "chat-application",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "toolArgs": [
                "--dart-define",
                "WEBSOCKET_ENDPOINT=<YOUR WEBSOCKET URI>",
                "--dart-define",
                "HTTP_ENDPOINT=your=<YOUR HTTP URI>"
            ]
        },
  ]
// ...
```

4. Open a device to run your application *(you can skip this step if you plug your physical device into your computer and plan to use it for debugging)*
  1. Open `Flutter: Select Device`
    1. With the UI on the top-right corner of VSCode,
    2. Or enter `Ctrl/Command + Shift + P` and type `Flutter: Select Device`.
  2. Select a device from the list *(you can emulate multiple devices)*

5. Open the **Run and Debug** panel (`Ctrl/Command + Shift + D`), select your build (it should be "awachat (dev-<YOUR NAME>)") from the dropdown menu, and to start the build

You should now be able to use the app on the emulator or your device and see the logs in real-time in the **Debug Console** tab (`Ctrl/Command + Shift + Y`) 🎉

## I forgot to note my `WebSocketURI` and my `HttpURI`

No worries 😉 

1. Connect to the [AWS console](https://signin.aws.amazon.com/)

2. Go to **Stacks** in [CloudFormation](https://console.aws.amazon.com/cloudformation/).

*Don't forget to select the correct region on the top right corner of your screen*

3. Select your stack. It should have the value of the parameter `Stack Name`.

4. Go to the **Outputs** tabs. You should see the missing `URI`'s.

## I'm done! How do I delete everything I created?

```
sam delete --stack-name name-of-your-stack
        Are you sure you want to delete the stack dev-<YOUR NAME> in the region eu-west-3 ? [y/N]: y
        Are you sure you want to delete the folder dev-<YOUR NAME> in S3 which contains the artifacts? [y/N]: y
# ...
```

# A tour of the codebase

## [`chat-application`](../../tree/main/chat-application)

Contains the code for the mobile application.

## [`chat-backend`](../../tree/main/chat-application)

Contains the code for the HTTP API and the WebSocket integration.

# Security

1. Don't share the link to connect to the [AWS Console](https://signin.aws.amazon.com/)
2. Don't use a simple password for your user
3. Activate MFA for your user
  1. Go to [IAM](https://console.aws.amazon.com/iamv2/)
  2. Select **Add MFA** and follow the instruction
4. If you think you leak your credentials at any point, don't wait and ask for help to revoke them.

<details><summary>[Outdated] Architecture overview</summary>

[![](https://mermaid.ink/svg/pako:eNp9U8GOgjAQ_ZWmJ0w0e_ewiUY3a7JriJB4WPZQ6IjNQkvaEmPEf99Ci1R0lwO0b9483kynF5wJCniOD4U4ZUciNYqXCU84Mo-q01yS6ojeilprkIuqKlhGNBMcfTkMeeC3TWsfg75rXQXta3IH71WwhxRFIvsBfR_aCs0OTivwN44GnD5aYxJSomAQ6pEd5EwZh0G_mDxywjotmDoG7vvPfxb7aEgf0HAzoNSIZl1z2hbe6jqpD1KmlCy6WGA3CtntBM1mr6iJtlEzMKO6qoTUN6rbe_47h07d9jmOQ7TmtBKM90QTu2v2k3ibax3EkuU5yGYoqUs3wdktiF7QJyhFcvBp4caSdkCoYewl09AVs0qD1ZmTUqyWfmPbhUu1Q9IaaNoCmt7SiGRtNEMljTXXH5K1YIrwZ6YZH_JI1Od22eO56dV9opMyQ3WXfoPtcT5eF6s0MtRxn6ovmfrrB34V1iGe4hJkSRg11_jSIgnWRyghwXOz5FBrSYoEJ_xqqHVFiYY1ZVpIPD-QQsEUk1qL6MwzPNeyhp60YsRMeelY118pf1z4)](https://mermaid.live/edit#pako:eNp9U8GOgjAQ_ZWmJ0w0e_ewiUY3a7JriJB4WPZQ6IjNQkvaEmPEf99Ci1R0lwO0b9483kynF5wJCniOD4U4ZUciNYqXCU84Mo-q01yS6ojeilprkIuqKlhGNBMcfTkMeeC3TWsfg75rXQXta3IH71WwhxRFIvsBfR_aCs0OTivwN44GnD5aYxJSomAQ6pEd5EwZh0G_mDxywjotmDoG7vvPfxb7aEgf0HAzoNSIZl1z2hbe6jqpD1KmlCy6WGA3CtntBM1mr6iJtlEzMKO6qoTUN6rbe_47h07d9jmOQ7TmtBKM90QTu2v2k3ibax3EkuU5yGYoqUs3wdktiF7QJyhFcvBp4caSdkCoYewl09AVs0qD1ZmTUqyWfmPbhUu1Q9IaaNoCmt7SiGRtNEMljTXXH5K1YIrwZ6YZH_JI1Od22eO56dV9opMyQ3WXfoPtcT5eF6s0MtRxn6ovmfrrB34V1iGe4hJkSRg11_jSIgnWRyghwXOz5FBrSYoEJ_xqqHVFiYY1ZVpIPD-QQsEUk1qL6MwzPNeyhp60YsRMeelY118pf1z4)

</details>
