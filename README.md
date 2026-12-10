<div align="center">

<h1>🕹️ steamidle</h1>

A three-file Node.js script that keeps a Steam session online, idles a fixed set of games and exposes a small health endpoint for hobby hosts.

![Runtime](https://img.shields.io/badge/Runtime-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Library](https://img.shields.io/badge/Library-steam--user-1B2838?style=for-the-badge&logo=steam&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-Steam%20Guard-1B2838?style=for-the-badge&logo=steam&logoColor=white)
![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![History](https://img.shields.io/badge/History-Single%20commit-lightgrey?style=for-the-badge)
![License](https://img.shields.io/badge/License-No%20license%20file-red?style=for-the-badge)

[Overview](#-overview) · [How it works](#-how-it-works) · [Configuration](#-configuration) · [Running](#-running-the-script) · [Defects](#-defects-and-hygiene-issues) · [License](#-license)

</div>

## 🧭 Overview

`steamidle` is a minimal Steam idling script. It logs a Steam account in with a username, a password supplied through an environment variable and a Steam Guard code generated from a shared secret, then reports a configurable persona status and starts idling four games through `steam-user`.

The repository contains two JavaScript files and a one-line README. There is no package manifest, no lockfile, no test suite, no CI configuration and no license file. The current README replaces the previous single heading.

The script depends on two npm packages, `steam-user` and `steam-totp`, and on a local helper that starts an HTTP server. The helper is required for its side effect only: it keeps the process reachable on port `8080` for hosts that expect a bound port.

## 📑 Table of Contents

- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Runtime Flow](#-runtime-flow)
- [Module Map](#-module-map)
- [Configuration](#-configuration)
- [Running the Script](#-running-the-script)
- [Defects and Hygiene Issues](#-defects-and-hygiene-issues)
- [Repository State](#-repository-state)
- [Project Tree](#-project-tree)
- [License](#-license)

## ⚙️ How It Works

`index.js` performs one logon and leaves the client connected:

1. It requires `steam-user`, `steam-totp` and the local `keep_alive.js` module.
2. It reads the account password from the environment variable `password` and the Steam Guard shared secret from the environment variable `shared`.
3. It creates a `steam-user` client and calls `logOn` with an account name, the password and a TOTP code produced by `steamTotp.generateAuthCode(shared_secret)`.
4. On the `loggedOn` event it prints the SteamID, sets the persona state to `7` and calls `gamesPlayed` with the hard-coded app IDs `730`, `440`, `570` and `1167630`.
5. `keep_alive.js` starts an HTTP server on port `8080` that answers every request with the text `I'm alive`.

The inline comment in `index.js` maps persona state `1` to online and `7` to invisible. The script uses `7`.

The account name is not read from the environment. A hard-coded account identifier is present in tracked source; the value is intentionally not reproduced in this README and is recorded as a hygiene issue below.

## 🗺️ Runtime Flow

```mermaid
flowchart LR
  ENV["Environment: password and shared"] --> IDX["index.js"]
  IDX --> TOTP["steam-totp generateAuthCode"]
  IDX --> USER["steam-user client"]
  USER --> STEAM["Steam network"]
  USER --> GAMES["gamesPlayed with four app IDs"]
  IDX --> KA["keep_alive.js"]
  KA --> HTTP["HTTP server on port 8080"]
```

There is no reconnect branch, no retry and no shutdown path. The process ends when Node exits or the host stops it; the script itself never calls `logOff`.

## 🧩 Module Map

| Path | Role | Notes |
| :-- | :-- | :-- |
| `index.js` | Entry point and logon flow | Reads two environment variables, builds the TOTP code, sets persona and starts idling |
| `keep_alive.js` | HTTP liveness helper | Binds port `8080`, replies `I'm alive` to every request; imported only for its side effect |
| `README.md` | Documentation | This file |

## 🔑 Configuration

| Setting | Where it lives | Meaning |
| :-- | :-- | :-- |
| Account name | Hard-coded in `index.js` | A hard-coded account identifier is present in tracked source; the value is not reproduced here |
| Password | Environment variable `password` | Steam account password |
| Shared secret | Environment variable `shared` | Steam Guard shared secret used to generate the TOTP code |
| Idled games | Hard-coded array in `index.js` | App IDs `730`, `440`, `570` and `1167630` |
| Persona state | Hard-coded value `7` | Invisible, according to the inline comment |
| Health port | Hard-coded `8080` in `keep_alive.js` | Port used by the liveness server |

Environment variable names are documented; their values are supplied at runtime and are not stored in the repository.

## 🚀 Running the Script

The script needs a Node.js runtime and the two npm dependencies. Because the repository has no `package.json`, the dependencies are installed manually and their versions are not pinned:

```bash
npm install steam-user steam-totp
```

Provide the credentials in the environment, then start the entry point:

```bash
export password="YOUR_STEAM_PASSWORD"
export shared="YOUR_STEAM_GUARD_SHARED_SECRET"
node index.js
```

A successful logon prints a line containing the SteamID and `Successfully logged on`. The optional health endpoint is available while the process runs:

```bash
curl http://127.0.0.1:8080
```

It returns `I'm alive`. The repository provides no build step, no test command and no container or service definition.

## ⚠️ Defects and Hygiene Issues

- **Hard-coded account identifier.** A Steam account identifier is committed directly in `index.js`. The value is not repeated in this README. It should be moved to an environment variable or a local untracked configuration file.
- **No dependency manifest.** There is no `package.json` and no lockfile. `steam-user` and `steam-totp` resolve to whatever the registry serves at install time, and the project declares no supported Node.js version.
- **No `.gitignore`.** Installing dependencies creates `node_modules/`, which is not excluded by any repository rule and could be committed accidentally.
- **No error handling.** The script registers no `error` listener on the `steam-user` client. `steam-user` emits `error` events, and an unhandled `error` event terminates a Node.js process. A failed logon or a dropped connection has no recovery path.
- **Implicit global assignment.** The client is assigned to `user` without `var`, `const` or `let`, creating an implicit global in non-strict CommonJS code.
- **No input validation.** A missing `password` or `shared` value is passed to the libraries unchanged; TOTP generation and logon then fail without a clear preflight message.
- **Silent operation.** Beyond the successful logon line, the script logs nothing. Failures, reconnects and game-session changes are not reported.
- **Hard-coded health port.** `keep_alive.js` always binds `8080`, which can collide with another service on the host, and it has no graceful shutdown handler.
- **Unused import contract.** `keep_alive` is required for its side effect only; the imported value is never referenced.
- **No license.** See the License section.

## 🗃️ Repository State

The repository is a single-commit project. Its only commit is `9c09a8a` from 2023-01-05, titled "Update index.js". There are no tags, no release artifacts and no history that documents the earlier state of the script.

The checkout is about 2 KB across three tracked files: `index.js`, `keep_alive.js` and `README.md`. The README previously contained only the heading `# steamidle`.

The code targets the public `steam-user` and `steam-totp` packages and the public Steam network. It contains no tests and no automation around dependency installation or process supervision.

## 🌳 Project Tree

```text
steamidle/
├── index.js        # Logon flow: env credentials, TOTP code, persona state and four idled games
├── keep_alive.js   # HTTP server on port 8080 that answers "I'm alive"
└── README.md       # This file, replacing the previous one-line heading
```

## 📄 License

This repository contains **no LICENSE file**. No license, terms or grant of rights are provided by the repository. Under default copyright rules, the source is all rights reserved by its author: no permission is granted to use, copy, modify or redistribute it.

The script depends on third-party npm packages, including `steam-user` and `steam-totp`, which remain under their own licenses. Those licenses are not included in this repository.
