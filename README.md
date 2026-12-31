# Lab 3: OAuth 2.0 Authentication and WebRTC Video Calling in BSL

## Project Overview
A group video call and chat web app. The server is written in Bonezegei Scripting Language (BSL) v1.3.4, and the frontend in HTML, CSS and JavaScript. Users sign in with Google or GitHub, join a WebRTC call and chat in real time. It was deployed on GitHub Codespaces.

## Group Members and Contributions
| Member | GitHub | Contribution |
|---|---|---|
| Hartzell Guiang | hartjail | Repository setup, secret protection, Codespaces configuration, Google and GitHub OAuth setup, origin check fix |
| Shanice Congson | shanice1025 | Login screen redesign |
| Lourd Robin Leyco | kilobyte-robin | Video call screen redesign |
| Divine Ongue | divineongue-sys | Chat panel redesign and documentation |

## Setup and Installation (GitHub Codespaces)
1. Install BSL:
   ```bash
   cd /tmp
   wget -O Bonezegei-x86.deb https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb
   sudo apt update && sudo apt install -y ./Bonezegei-x86.deb
   cd -
   ```
2. Install dependencies: `bzg install`
3. Create the config file: `cp config.example.bzg config.bzg`
4. In `config.bzg`, add your OAuth client IDs and secrets, and set `baseUrl` and both redirect URIs to your Codespace address. Keep `serverPort = 8080`, `useTLS = false` and `allowedOrigin = "http://localhost:8080"`.
5. In Google and GitHub, register the same redirect URIs (`/google-callback` and `/github-callback`).
6. Start the server with `bzg run`, then set port 8080 to Public in the Ports tab.

No SSL certificate is needed on Codespaces because it handles HTTPS. `config.bzg` is ignored by Git so that secrets are not uploaded.

## Code Implementation and UI Modifications

### Login view
A split-screen layout with a headline panel, styled sign-in buttons, and loading and error states.
```css
#login { min-height:100vh; display:grid; grid-template-columns:1.2fr 1fr; }
```

### Video call view
A header with the user's avatar, status and participant count, a responsive video grid, name badges, avatar fallbacks, a speaking highlight and a floating control bar.
```css
.videos { grid-template-columns:repeat(auto-fit,minmax(min(100%,17rem),1fr)); }
figure.speaking { border-color:var(--amber); }
```

### Chat panel
Message bubbles with avatars. Your own messages appear on the right, and the panel moves below the video on small screens.
```js
entry.className = user === selfUser ? "chat-entry me" : "chat-entry";
```

### Backend changes (`app.bzg`)
- The port and TLS setting now come from `config.bzg`.
- Logout and call signaling check `allowedOrigin` instead of `baseUrl`, because the Codespaces proxy sent the origin to our server as `http://localhost:8080`. This check is weaker than on a directly hosted server.
```
server.getHeader("Origin") != allowedOrigin
```

## Terminal Output Logs
### `bonezegei --version`
```
Bonezegei Script Interpreter v1.3.4
Author: Jofel A. Batutay (Bonezegei)
Build Version: v1.3.4a (New Repo)
Platform: Linux
```
### `bzg install`
```
Reading dependencies from package.json...
 Installed   'http' for arch=x86
```
### `bzg run`
```
Running 1 script(s) concurrently...
[bzg run] Starting 'start': bonezegei app.bzg
[bzg] calling bzg_native_init in lib/http/http.so
Open https://effective-adventure-x55pxqrwj999cv44g-8080.app.github.dev
```

## Screenshots
### Login screen
![Login screen](docs/login.png)

### Video call and chat
![Call with chat](docs/call-chat.png)

### Call controls
![Call controls](docs/call-controls.png)

### GitHub sign-in
![GitHub authorization](docs/github-login.jpg)

### Full-group video call
![Full-group video call](docs/group-call.png)

## Demo Video
[Watch the demo](https://drive.google.com/file/d/1GYIct0qYM7jm2qPbrY0_ySDvcokoNaZB/view?usp=drive_link)
