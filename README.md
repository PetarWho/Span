# Span

<img src="assets/icon.png" width="96" align="right" alt="">

Copy files and folders between Windows, macOS and Linux computers and Android phones, encrypted.

![The two-pane window: this computer on the left, the other computer on the right, transfers in the middle](assets/screenshot.png)

Your folders are on the left, the other computer's shared folder is on the right, and you drag items across in either direction.
It works on your local network out of the box. If you add your own relay server, it also works between different locations.

- **Two-pane window**: browse this computer on the left and the other computer's shared folder on the right.
  Drag from left to right to send, and from right to left to download. You can also drop files from Explorer, Finder or your Linux file manager straight onto the right pane.
- **Shares one folder only**: each computer chooses one folder to share (by default `Downloads/Span`).
  Another computer can open it only after you click **Allow**, and it can't see anything outside that folder.
- **Finds other computers automatically**: any computer running the app on your network shows up in the list by name.
- **End-to-end encrypted**: each connection uses a fresh X25519 key exchange and AES-256-GCM.
  Nobody in between can read the files or file names, not even a relay server.
- **Verification code**: both screens show the same 6-digit code. If the codes match, nobody is intercepting the connection.
- **Detects tampering**: if any data is changed or corrupted along the way, the transfer is rejected and the partial file is deleted.
- **Chat**: pass text and snippets between the computers. Copy something here, paste it over there. It uses the same encryption as your files.
- **Sets up the firewall for you**: on first run the app offers to allow itself through the firewall. You just approve the admin prompt.
- **Optional relay**: off by default. Turn it on to reach computers in other places.
- **Has a window and a command line**: the command line suits servers and SSH sessions.
- **Android app**: open a computer's shared folder from your phone, send files with "Share > Span" from any app, and let computers open the phone's Span folder. See [Android](#android).

## Download

Ready-made apps for **Windows, macOS, Linux and Android** are on the [releases page](https://github.com/PetarWho/Span/releases/latest).
They need nothing else installed. A new release is built automatically on every change to the code.
To run from source instead, see the requirements below.

## Requirements

- Python 3.8 or newer on each computer.
  - **Windows** and **macOS**: install it from [python.org](https://www.python.org/downloads/).
  - **Linux**: usually already installed.
- Two free packages: `cryptography` (encryption) and `PySide6` (the window, about 70 MB).
  **The app offers to install them the first time you open it.** To install them yourself:
  `python -m pip install cryptography PySide6`.
  On Linux distributions that block pip, use your package manager (for example `sudo apt install python3-cryptography python3-pyside6.qtwidgets`) or a virtual environment.
  On a Mac with Homebrew's Python, which also blocks pip, create a virtual environment once.
  `run.command` and `run.sh` use it automatically:
  `python3 -m venv ~/.span-venv && ~/.span-venv/bin/pip install cryptography PySide6`
- If PySide6 can't be installed, the app falls back to a simpler window (`python span.py gui --classic`). That window needs `python3-tk` on Linux.

## Usage

Start the app on **both** computers:

| Windows | macOS | Linux |
|---|---|---|
| double-click `run.bat` (or `python span.py`) | double-click `run.command` (or `python3 span.py`) | `./run.sh` (or `python3 span.py`) |

The first time it starts, the app asks to allow itself through the firewall. Click **Yes**, then approve the administrator prompt.

**On a Mac, the first time:**
- **Opening `run.command`:** macOS blocks downloaded scripts, so right-click it and choose **Open**.
- **Local Network access:** macOS 15 and later also asks whether Span (or Terminal, if you started it there) may find devices on your local network. Click **Allow**.
  Without it, Span can't see or reach other computers. You can change it later in System Settings > Privacy & Security > Local Network.

To copy files:

1. On the right, double-click the other computer, or type its IP address and click **Open**.
2. The other computer is asked whether to let you open its shared folder. The middle of your window and their prompt both show a verification code.
   They should click **Allow** only if the codes match.
3. Drag files or folders across. Drop them on a folder to put them inside it.
   - Left to right sends them to the other computer.
   - Right to left downloads them to the folder you have open on the left.
   - Double-clicking a file on the right downloads it to your current folder.

Transfers appear in the middle with progress and a cancel button.
When someone has your shared folder open, the middle shows their name with a **Disconnect** button.
**Settings** has your computer name, which folder you share, and the relay options.
**Shared folder** (top left) shows you what other computers can see.

### Command line

```
python span.py receive                 # wait for files, asks y/n for each transfer
python span.py receive -y -d ~/inbox   # auto-accept, save into ~/inbox
python span.py list                    # show computers running the app
python span.py send DESKTOP-ABC report.pdf photos/
python span.py send 192.168.1.20 movie.mkv
python span.py chat DESKTOP-ABC        # chat in the terminal (see Chat below)
python span.py firewall                # allow the app through the firewall
python span.py gui --classic           # the simple single-window app
```

Files sent from the command line land in the receiver's shared folder.

## Android

The Android app is in [`mobile/`](mobile). It's built with Flutter and speaks exactly the same encrypted protocol, so phones and computers work together.

**Install it:** download `Span.apk` from the [releases page](https://github.com/PetarWho/Span/releases/latest) or build it yourself (below), open it on the phone, and allow installing from that source when Android asks. Newer versions install over older ones and keep your settings.

**Using it:**
- **From the phone:** open Span. Computers running Span on the same Wi-Fi appear under **Other computers**. Tap one; the computer asks whether to allow it, and both screens show the same verification code.
  Then tap a folder to open it, tap a file to download it, or long-press to select several. **Send files here** uploads from the phone.
- **Share > Span:** in any app (Photos, Files, ...), share one or more files, pick **Span**, then choose the open folder or a computer. A computer you haven't opened is asked to accept.
- **From a computer:** the phone appears in the computer's list like any other computer. Opening it asks the phone to allow access to its **Span folder** (`Download/Span`), which is also where received files are saved.
- **Away from home:** turn on the relay in the app's settings, with the same address and password as your computers.

**Good to know:**
- Keep Span open on the phone while transferring. Android may pause it in the background.
- A computer that opens the phone sees only the files Span itself saved in `Download/Span`. Android doesn't let apps list files that other apps put there.

**Build it yourself** (needs [Flutter](https://flutter.dev)):

```
cd mobile
flutter build apk --release        # result: build/app/outputs/flutter-apk/app-release.apk
```

`flutter test test/interop_test.dart` checks the Dart protocol against `span.py` in both directions, including through the relay. It needs Python with `cryptography`.
## Chat

Sometimes you only need to move a bit of text: a command, a link, a password, a few lines of code.
Click **Chat** at the top of the window to open the chat pane next to the other computer's folder.

- When you open another computer's shared folder, a chat with it opens too. You don't need to approve anything extra.
  To chat without opening a folder, choose the computer on the right and click **Start a chat**. They click **Allow** after checking the verification code.
- **Enter** sends. **Shift+Enter** starts a new line.
- **Send clipboard** (or **Ctrl+Shift+V** anywhere in the window) sends whatever text is on this computer's clipboard.
- **Copy last** (or **Ctrl+Shift+C**) puts the last message you received on this computer's clipboard, ready to paste.
  Every message also has its own **Copy** link.
- When a message arrives while the chat is hidden, the **Chat** button turns green and shows how many are waiting.

Each message can be up to **64 KB** of text, which is plenty for a config file or a long log excerpt.
Anything bigger is refused with a note saying so. Drag it across as a file instead.

Messages go over the same encrypted, tamper-checked connection as your files, and a relay can't read them either.
They're kept only in memory: when you close Span, the chat history is gone. Nothing is written to disk.

From the command line, which is handy over SSH:

```
python span.py chat DESKTOP-ABC                  # chat in the terminal; the other side clicks Allow
python span.py chat DESKTOP-ABC -m "hello"       # send one message and exit
cat notes.txt | python span.py chat DESKTOP-ABC  # send a file's text as one message
```

In a terminal chat, type a line and press Enter to send it. Type `/paste` to send several lines as one message
(finish with a line holding just `.`), and `/quit` to leave.
`python span.py receive` also accepts chat requests: it asks you first, prints what arrives, and sends what you type.

The other computer needs a version of Span that has chat. Files still work with older versions.
If one side is older, the chat pane says chat isn't available there.

## Firewall

The app uses **UDP 50505** to find computers and **TCP 50506** to transfer files.
When it starts, it checks whether the firewall allows these ports. If not, it offers to add the rules and asks for admin permission:

- **Windows**: the app adds two Windows Firewall rules named "Span". They allow these ports only from your local subnet and from Tailscale addresses (100.64.0.0/10).
  The rules apply on every network type, because Windows often marks home Wi-Fi as "Public".
  To remove them: `netsh advfirewall firewall delete rule name="Span (TCP)"` (and the same with `(UDP)`).
- **macOS**: the macOS firewall works per app rather than per port. If it's turned on, Span asks for your administrator password once and adds itself to the allowed apps.
  If the firewall is off, which is the macOS default, nothing needs to change.
- **Linux**: if `ufw` or `firewalld` is active, the app opens the ports using `pkexec` (a graphical password prompt), or `sudo` from the command line.
  If neither is active, nothing needs to change.

If you clicked "No", use **Allow through firewall** at the top of the window, or run `python span.py firewall`.

If computers don't see each other but typing an IP address works, only discovery is blocked.
That's common on guest Wi-Fi and some routers ("AP/client isolation").

## Relay server (optional, for computers in different places)

By default the app works **only on your local network**. If you have a server that both computers can reach,
such as a cheap VPS, you can run a relay on it. Then:

- Computers on the same network still connect **directly**, which is fastest.
- Computers somewhere else appear in the list as **"Through your relay server"**.
- If the relay is down or not set up, everything still works locally.
- The relay only forwards encrypted bytes. It never has the keys, so it can't read files or file names.
  The verification code protects you even from a relay that tries to intercept.
- The laptops only make outgoing connections to the relay, so they need no port forwarding.

**On the server:** copy `span.py` there. The relay needs only Python, not the extra packages.

```
python3 span.py relay --password CHOOSE-A-LONG-PASSWORD      # listens on TCP 50507
sudo ufw allow 50507/tcp                                       # if ufw is on
```

To keep it running after you log out, use a systemd service (`/etc/systemd/system/span-relay.service`):

```ini
[Unit]
Description=Span relay
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 /opt/span/span.py relay
Environment=SPAN_RELAY_PASSWORD=CHOOSE-A-LONG-PASSWORD
DynamicUser=yes
Restart=always

[Install]
WantedBy=multi-user.target
```

Then run `sudo systemctl enable --now span-relay`.

**On each computer:** open **Settings**, tick **Use a relay server**, and enter `your-server.com:50507` and the password.
From the command line, add `--relay your-server.com:50507 --relay-password ...` to `receive`, `send` or `list`.
Once you've saved relay settings in the window, the command line uses them too. Add `--no-relay` to skip them.

The relay password only controls who can *use* your relay. It's sent unencrypted to the relay and stored in `~/.span.json`.
It doesn't protect your files; the end-to-end encryption does that. Use a password you don't use anywhere else.

> **No server?** If both computers run [Tailscale](https://tailscale.com), you don't need a relay.
> Type the other computer's Tailscale IP (100.x.x.x) on the right and click **Open**. The firewall rule already allows Tailscale addresses.

## How releases are built

[`.github/workflows/release.yml`](.github/workflows/release.yml) runs on every push to `main`:

1. **Version:** the number is `VERSION` plus the build number, for example `1.0.7`. Edit `VERSION` to start a new series.
2. **Desktop:** Windows, macOS and Linux are built with PyInstaller on GitHub's machines. Each build runs `span selftest` (an encrypted round trip, the Qt window, the icons) before it's kept.
3. **Android:** the interop tests run first, then the APK is built and signed with the release key from the repository secrets
   (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`).
4. **Release:** a release is published only if every build and test passed.

Keep a backup of the Android signing key. If it's lost, phones can't update to new APKs and have to uninstall first.

## Make a standalone .exe / binary (optional)

```
pip install pyinstaller cryptography PySide6
# Windows
pyinstaller --onefile --windowed --name Span --icon assets/icon.ico --add-data "assets;assets" span.py
# macOS (creates Span.app)
pyinstaller --windowed --name Span --icon assets/icon.icns --add-data "assets:assets" span.py
# Linux
pyinstaller --onefile --windowed --name span --add-data "assets:assets" span.py
```

The result is in `dist/`. Build on each OS you want a binary for.
The Mac app isn't signed, so the first time, right-click `Span.app` and choose **Open**.

### Linux menu entry (optional)

Save this as `~/.local/share/applications/span.desktop`, changing the paths to where you put the app:

```ini
[Desktop Entry]
Type=Application
Name=Span
Exec=python3 /opt/span/span.py
Icon=/opt/span/assets/icon.png
Categories=Network;FileTransfer;
```

### App icon

The icon is drawn in code by `tools/make_icon.py`: a file crossing between a blue and a green pane, the same colours the window uses for "this computer" and "the other computer".
Run `python tools/make_icon.py` to regenerate the files in `assets/`: `icon.ico` for Windows, `icon.icns` for macOS, and PNGs for Linux.

## Security details

- **Key exchange**: a fresh X25519 key pair for every connection, with a hash commitment. That way a man-in-the-middle can't search for keys that produce matching verification codes.
  HKDF-SHA256 derives one key per direction, the 6-digit code, and a per-connection binding value.
- **Encryption**: every chunk (1 MB) is encrypted and authenticated with AES-256-GCM using a counter nonce. Modified, replayed, reordered or truncated data is rejected.
- **Shared folder access**: a computer you allow gets a session key, delivered over the code-verified connection.
  Every later connection proves it holds that key with an HMAC tied to that specific connection, so the key is never sent again and a man-in-the-middle can't reuse it.
  Paths are checked so nothing outside the shared folder can be listed, read or written, including through symlinks.
  Disconnecting someone, or closing the app, ends their access.
- **Chat**: each chat is its own connection with a fresh key exchange and AES-256-GCM, just like a transfer.
  A chat that comes with an open shared folder proves itself with that folder's session key. A chat-only request needs **Allow** and a matching code.
  Text from the other computer is always shown as plain text, never as formatting or links. On the command line, control characters are removed so a message can't send escape codes to your terminal.
- **What's not hidden**: discovery broadcasts on the local network include the computer's name.
  If you turn on "Accept files sent to me without asking", you also skip the verification code check for sends from the command line, so leave it off on networks you don't trust.
