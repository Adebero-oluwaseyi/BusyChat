# BusyChat

BusyChat is a local network chat and file sharing server. Run one copy on an always-on host connected to the school network. Students open the printed address in their browser and pair using a device name and the four-digit PIN shown in the host terminal; student devices do not need to download the executable. It supports text chat, voice notes, and arbitrary file attachments without internet access after connecting to the school Wi-Fi.

The host listens on all of its network interfaces and prints its available LAN addresses. Devices on different school Wi-Fi networks can use the same host only if the campus network routes traffic between those Wi-Fi networks and permits access to the host. A school login portal being reachable from each Wi-Fi does not by itself establish that devices can reach one another. If networks are isolated, school IT must allow access to the host; UDP auto-discovery also usually stays within one Wi-Fi/VLAN, so use the host address directly across networks. Allow inbound TCP on the configured HTTP and HTTPS ports (8080 and 8443 by default); UDP 8081 is only for local discovery.

The school login page at `https://internet.aul.edu.ng/login` is not the BusyChat server address. Authenticate to the school network if required, then open the LAN address printed by the host. The online Circle app remains separate and is not connected to this local server.

The application uses only the Go standard library and has no runtime service dependencies. The browser UI is embedded in the executable.

## Run

Install Go 1.22 or newer, then from this directory:


```sh
go run .
```

The server prints HTTP and HTTPS addresses, a Root CA download address, and a fresh pairing PIN. Install the Root CA on each phone and enable full trust before opening the HTTPS address; this allows mobile browsers to grant microphone access without accepting a newly generated certificate warning every time. The CA certificate is stored under `.busychat-tls`; its private key stays on the host. On LAN HTTP, the voice-note control links to the certificate download and HTTPS page while preserving pairing.

On Android, download the CA certificate and install it from **Settings → Security → Encryption & credentials → Install a certificate → CA certificate** (menu names vary by phone). On iPhone, download and install the profile from **Settings → General → VPN & Device Management**, then enable it under **Settings → General → About → Certificate Trust Settings**. Verify the downloaded certificate fingerprint against the one printed in the host terminal.

An optional UDP discovery listener on port 8081 responds to the ASCII datagram `BUSYCHAT_DISCOVER` with the HTTP server URL. Files are written to `./received_files`; chat history loads from and saves to `chat_history.json`, while group and private chat membership is saved to `conversations.json`. The pairing PIN and paired browser tokens are saved locally in `busychat_pairing.json`, so existing browsers reconnect after a server restart without pairing again. Use **Paired devices** in the UI to revoke a browser or rotate the PIN. Keep the pairing file private because it contains access credentials. Private conversations and groups are only listed and delivered to their members. Set `BUSYCHAT_PORT` or `BUSYCHAT_HTTPS_PORT` to change the listeners, or `BUSYCHAT_PERSIST_HISTORY=0` to keep message history in memory only. Previous Local WhatsApp pairing, TLS, browser, and `DROP_*` settings are migrated or accepted for compatibility.

The chat input has an attachment button for any file type. Pasting a screenshot into the message box uploads it as an inline image.

Voice-note recording uses the browser microphone and therefore requires the HTTPS address on phones. Install and trust the local Root CA as described below; normal text chat, playback, and file uploads do not require microphone permission.

## Windows install and updates

The host operator needs only the Windows executable; distribute `BusyChat.exe` or a ZIP containing that executable, not the source tree. Run it on the machine that will host the chats and keep that machine awake and connected to the school network. On first run, allow the app through Windows Firewall for the school network. Students join from their browsers using the printed LAN address; they do not install or run the EXE.

For a Start Menu/Desktop installation, place `BusyChat.exe` beside `install.cmd` and double-click `install.cmd`. It installs the app under `%LOCALAPPDATA%\BusyChat`. To update, place a newer `BusyChat.exe` beside `update.cmd` and double-click it. The installer migrates an existing `%LOCALAPPDATA%\LocalWhatsApp` installation and preserves pairing, chats, conversations, media, and TLS files. The `.cmd` launchers avoid Windows opening PowerShell files in Notepad.

## Free online companion

The separate `online/` folder contains a small standard-library Go service for profile IDs and important notes. Run it locally with `go run .` from that folder, or deploy it to Render as a Web Service with build command `go build -o online .` and start command `./online`. Set `DATA_FILE=/var/data/data.json` if using a Render persistent disk. The starter service is intentionally simple and stores notes as JSON; it is suitable for a small private group, not large-scale storage. The online PWA can later be connected to the LAN app with explicit Push online/Pull online actions.

In the Circle online app, add group members using their matric numbers. Profile IDs are for profile links, not group membership.

The Circle app includes separate Home, People, Messages, Notifications, Groups, Files, My updates, Saved posts, Courses, Events, Profile, and Settings views, with a global search and saved appearance and refresh preferences.

The Profile page lets members edit their display name and bio, add a cropped profile photo, and choose whether to be searchable by everyone on Circle or visible only to accepted connections. Members separately choose who can see their matric number: only themselves, accepted connections, or everyone on Circle. People search respects profile visibility; profile pages require a Circle sign-in.

Copying an update link makes that specific update available to anyone with the link who signs into Circle.

Authors can delete their own updates from the Home feed or My updates page. Deleting an update also disables its share link.

Circle members can send and accept classmate connection requests by matric number. Updates can be shared with accepted connections or kept private; connection-only updates are excluded from other members’ feeds.

Members can react to and comment on updates they are allowed to access. Comments, reactions, and connection activity appear in the Notifications inbox; profile owners and accepted connections can interact, while viewers using an update link get read-only access.

Updates can include a photo alongside text, or a photo by itself. Photos are compressed to JPEG and limited to 512 KB and 1280 by 1280 pixels; update photos follow the same audience and sharing permissions as the update.

Members can add a poll to an update with two to six options, change their vote, and see live vote totals. The Events view lets members create dated, located events and RSVP going, maybe, or declined; events follow private or connections-only audience rules.

The Courses board lets signed-in members share course-code-tagged study resources (details and/or an external link) and important updates, then browse by course or post type. Authors can delete their own course posts.

Members can save posts into a private Saved posts view. Saved updates remain subject to their original visibility, and deleted updates are removed from saved lists.

Accepted connections can start private one-to-one chats from People or a shared connection profile. Messages show profile photos and offer profile viewing, private nicknames, group creation, and blocking. Blocking removes a prior connection and hides the private chat; unblocking restores that connection, while shared group chats remain unaffected. Blocked members can be unblocked from People. Group creation is also available from Messages and still uses matric numbers.

Group owners can create and revoke invite links from a group chat. A link previews the group and requires the signed-in member to choose Join before the conversation is accessible. Revoking the link immediately disables it.

The Messages inbox shows recent activity and unread counts; opening a conversation marks incoming messages as read, and new messages also appear in Notifications.

Create private chats or named groups from the chat toolbar by selecting currently online paired devices. Groups support adding online devices, renaming, and leaving. The chat selector shows unread counts and the latest message; search and the Media filter work within the selected conversation. Clearing a chat removes its conversation history for all members.

## Build locally

```sh
go build -trimpath -ldflags="-s -w" -o BusyChat.exe .
```

Cross compile from PowerShell:

```powershell
$env:CGO_ENABLED = '0'
$env:GOOS = 'windows'; $env:GOARCH = 'amd64'; go build -trimpath -ldflags='-s -w' -o BusyChat.exe .
$env:GOOS = 'darwin';  $env:GOARCH = 'arm64'; go build -trimpath -ldflags='-s -w' -o BusyChat-macos-arm64 .
$env:GOOS = 'linux';   $env:GOARCH = 'amd64'; go build -trimpath -ldflags='-s -w' -o BusyChat-linux-amd64 .
Remove-Item Env:GOOS, Env:GOARCH, Env:CGO_ENABLED
```

For Intel macOS, use `GOARCH=amd64`; for ARM Linux, use `GOARCH=arm64`. On macOS/Linux shells, prefix each command with `CGO_ENABLED=0 GOOS=... GOARCH=...` and use `-o BusyChat`.
