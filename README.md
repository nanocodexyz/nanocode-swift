# nanocode-swift

The [nanocode](https://nanocode.xyz) durable agent harness on Apple platforms: Claude and Codex agents that run natively inside a macOS or iOS app, with durable sessions in a local SQLite file, Code Mode cells in an embedded QuickJS, Nanocode's workspace tools (on iOS, where apps cannot start processes, over [nanocode-ts](https://github.com/nanocodexyz/nanocode-ts)'s simulated bash on the app's real files, with WebAssembly and WASI programs on an embedded wasmi, and `python3` with numpy, matplotlib and pip on nanocode's own Python, linked into the library), device tools, hands and runners, and models and tools paid per request over MPP with a Tempo ID access key. It is the Swift sibling of [nanocode-ts](https://github.com/nanocodexyz/nanocode-ts): the same harness, compiled into a static library instead of WebAssembly, with its UI written in AppKit and UIKit.

<table>
  <tr>
    <td><img src="assets/demo-chatgpt.gif" alt="ChatGPT-style demo on macOS: GPT-6 Luna writes and runs a JavaScript cell, then shows the first 12 primes as a table" width="100%"></td>
    <td><img src="assets/demo-claude.gif" alt="Claude-style demo on macOS: Claude Haiku 5.5 calls device_info and answers with a Swift snippet" width="100%"></td>
  </tr>
  <tr>
    <td align="center">ChatGPT style · GPT-6 Luna runs a Code Mode cell</td>
    <td align="center">Claude style · Claude Haiku 5.5 calls a device tool</td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="assets/demo-chatgpt-phone.gif" alt="ChatGPT style at phone width in dark mode" width="260"></td>
    <td><img src="assets/demo-claude-phone.gif" alt="Claude style at phone width in dark mode" width="260"></td>
    <td>The same views at 390 points wide, in dark mode: the sidebar becomes a drawer, the header gains its sidebar and new-chat buttons, and the bubbles, hero and composer follow the clones' mobile layout. Each recording is the demo app with a real model, paid through a Tempo ID access key.</td>
  </tr>
</table>

## Durability, on the device or in the cloud

The demo app runs the same agent in one of three places (Settings, or View ▸ Run on… on the Mac):

- **This device.** The Rust SDK runs inside the app and journals every turn in a local SQLite file. A turn the app was killed in the middle of resumes from its checkpoint the next time the app opens; on iOS the app also asks for background time while a turn runs.
- **Cloudflare.** The agent runs in the [Cloudflare demo](https://nanocode.xyz/cloudflare)'s Durable Object. The app is a native client of it, so the turn keeps going while the phone sleeps or the app is closed, and the app catches up from its event cursor when it comes back. The app can also attach this device as the cloud agent's hand, so the agent's Code Mode cells and device tools (`device_info`, `open_url`, `clipboard`, `speak`) run on the phone or Mac.
- **Vercel.** The same, with the agent in the [Vercel demo](https://nanocode.xyz/vercel)'s Workflow.

Images the agent shows, such as a matplotlib chart, draw under the cell that made them wherever it runs: `RemoteSession` fetches the `nanocode-blob:` sources Cloudflare keeps a tool's images under (with the session's headers, cached by their BLAKE3 key) and the workspace files a cell names from either deployment, and a session on this device reads its own workspace through `WorkspaceImages`. A turn the deployment refuses after its stream opened, such as a model it does not serve or a spent visitor budget, ends with the deployment's error instead of waiting for events that never come.

<table>
  <tr>
    <td><img src="assets/demo-cloudflare.gif" alt="Claude-style demo with the agent in the Cloudflare Durable Object: Claude Haiku 5.5 calls device_info on this Mac, attached as the session's hand" width="100%"></td>
    <td><img src="assets/demo-vercel.gif" alt="ChatGPT-style demo with the agent in a Vercel Workflow: GPT-6 Luna runs a JavaScript cell and answers 5050" width="100%"></td>
  </tr>
  <tr>
    <td align="center">Cloudflare · the cloud agent runs <code>device_info</code> on this Mac, its hand</td>
    <td align="center">Vercel · GPT-6 Luna runs a Code Mode cell in the Workflow</td>
  </tr>
</table>

```swift
let store = try RemoteStore(directory: dataDirectory.appendingPathComponent("remote"))
let session = RemoteSession.create(server: .cloudflare(), store: store, provider: .claude, model: "claude-haiku-5-5", thinking: "low")
await chat.attach(session)
await chat.send("What device am I on?")
```

## Products

| Product | What it is |
| --- | --- |
| `Nanocode` | The runtime over the Rust library: `NanocodeRuntime`, `Session`, `Chat`, `Wallet` and `WalletMonitor`, hands, runners and the model catalog, and `RemoteSession` for agents that run on a Cloudflare or Vercel deployment. |
| `NanocodeKit` | Native AppKit (macOS) and UIKit (iOS) UI from one source: `CloneViewController` with the ChatGPT and Claude skins of nanocode-ts's clone apps, and `NanocodeChatViewController` for a conversation in your own window. |
| `NanocodeCore` | Plain Swift, no Rust: events, the paced `Transcript`, tool cells and the images they carry (`ImageSource`, fetched through the host's `ImageResolver`), turns, the markdown parser and syntax highlighter, for apps that render nanocode events they receive some other way. |
| `NanocodeViews` | SwiftUI views over `NanocodeCore`, for SwiftUI hosts. |
| `NanocodeComputer` | macOS computer use over Accessibility and ScreenCaptureKit, served as an MCP server on stdio from inside your app, so the app's own permissions cover it. No Rust. |

`Package.swift` downloads the prebuilt `NanocodeFFI` XCFramework that `ffi-release.json` names (206 MB zipped for ffi-e10dfeb89297f0aa31dc, most of it Python and its compiled packages, with macOS for arm64 and x86_64, iOS, and the iOS simulator for arm64 only: the SDK does not build for the Intel simulator), so depending on the package builds no Rust. An app that uses only `NanocodeCore`, `NanocodeViews` or `NanocodeComputer` sets `NANOCODE_WITHOUT_FFI=1` where it resolves packages, and SwiftPM leaves the XCFramework out instead of downloading it.

## Python

`python`, `python3`, `pip` and `pip3` in the simulated shell run nanocode-python, the SDK's Python 3.14 (RustPython with nanocode's C API), compiled into the static library for every platform it ships: no web view, no download and no network on first use. Scripts run on the app's real files, read stdin and `sys.argv`, and start shell commands through `subprocess`. numpy 2.5.5, matplotlib, Pillow, contourpy, kiwisolver, PyYAML, regex, msgpack, ujson and MarkupSafe are compiled in; `pip install` fetches pure-Python wheels from PyPI into `<data_dir>/python/site-packages`, where they stay for later runs. On the Mac a release build imports numpy in about 0.4 s and saves a matplotlib PNG in about 1 s.

## Quickstart

```swift
import NanocodeKit

let runtime = try NanocodeRuntime.standard(named: "My App")
let session = try await runtime.open(SessionConfiguration(provider: .claude, model: "claude-haiku-5-5"))
let chat = Chat()
await chat.attach(session)

let controller = NanocodeChatViewController(chat: chat, skin: .claude)
```

With no API key configured, sessions pay in MACH over MPP with an access key from Tempo ID (`WalletMonitor.connect()`): the library asks [id.tempo.xyz](https://id.tempo.xyz) for the key through its device grant as `cli:nanocode`, the owner approves the shown code with a passkey, and the key, limited to 2 MACH plus 0.1 USDC.e and 0.1 pathUSD in fees for a day, stays in the Keychain. `fundingURL(account:)` opens Tempo ID's deposit page to buy MACH. `SessionConfiguration` also takes instructions, host tools (`HostTool`), a workspace directory, MCP servers and hands.

## Examples

- `Examples/Demo` is the nanocode.xyz demo: an AppKit app for macOS and a UIKit app for iOS, in the ChatGPT or Claude style, with conversations from the store, the model menu, Tempo ID sign-in, device tools (`device_info`, `open_url`, `clipboard`, `speak`, and with the user's permission photos, contacts, calendar, reminders, location, notifications, the microphone, Bluetooth, messages and email drafts, Shortcuts, and on iOS the camera, motion and music), a workspace folder chosen from Finder or the Files app, a computer attached through the relay and this device as a hand. Run `xcodegen generate` in it and open `NanocodeDemo.xcodeproj`.
- `Examples/Demo/AppKit` and `Examples/Demo/UIKit` are the smallest hosts: an `NSWindow` and a `UINavigationController` around `NanocodeChatViewController`.
- `Examples/Console` is a terminal client: `Console remote cloudflare|vercel [prompts…]` chats with a deployment and reopens the conversation from its journal, `Console remote-resume [id]` follows a turn a killed process left running and saves the images it shows, `Console bash <script>` runs a script in the simulated shell, and `Console hand <url> <token>` makes the process a hand.

## Building the library

`scripts/build-ffi.sh` builds the Rust crate in `src/` against the SDK at `sdk-revision.json` (nanocode f5493919e, from a checkout of [nanocodex](https://github.com/nanocodexyz/nanocode) beside this one) and writes `build/NanocodeFFI.xcframework`, which the package then uses instead of the release. `scripts/build-shell.sh` bundles nanocode-ts's simulated bash, with its `pip`, into the package's resources from the revision in `ts-revision.json`.

CI (`.github/workflows/ci.yml`) runs on every push: it builds the package with the release and without the FFI, the Console, C and Python examples, and the demo for macOS and the iOS simulator, and runs `cargo check` on the crate against the SDK revision.

## License

MIT or Apache-2.0.
