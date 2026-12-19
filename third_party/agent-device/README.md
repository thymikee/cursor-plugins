# agent-device

Test mobile apps from Grok Build or Cursor with [agent-device](https://github.com/callstack/agent-device) by Callstack.

## Setup

Install the CLI in the environment where the agent runs. It requires Node.js 22.12 or later.

```sh
npm install -g agent-device@latest
agent-device doctor
```

For local iOS testing, use a Mac with Xcode and an installed simulator runtime. For Android, set up an emulator and Android platform tools. See the [installation guide](https://agent-device.dev/docs/installation).

## Try it

With your app installed on a local simulator, ask your agent:

> Use agent-device to open my app on the local iOS simulator. Check the sign-in screen and save a screenshot. If no simulator is available, stop.

The four skills cover device interaction (`agent-device`), platform setup and testing (`ios-simulator`, `android-emulator`), and exploratory testing with evidence (`dogfood`).

## Optional hosted devices

Local testing needs no DeviceRouter account. [DeviceRouter](https://router.agent-device.dev/) offers paid hosted iOS simulators and Android emulators. It requires separate access and credit. The plugin does not include device time.

Follow the [hosted quickstart](https://router.agent-device.dev/docs/quickstart) to sign in. Ask the agent to compare offers before booking. Approve a time limit and a spending cap for each session. Use a unique session name and confirm disconnection when the test ends. If disconnection fails, billing can continue until the session limit.

## License

MIT. The skills and logo come from [Callstack's agent-device repository](https://github.com/callstack/agent-device).
