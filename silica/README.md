# Silica Animus

![](https://img.shields.io/badge/-%20-ffc84c)![](https://img.shields.io/badge/-%20-ba4cff)![](https://img.shields.io/badge/-%20-4cffd5)![](https://img.shields.io/badge/-%20-ff754c)![](https://img.shields.io/badge/-%20-674cff)![](https://img.shields.io/badge/-%20-4cacff)![](https://img.shields.io/badge/-%20-ff4c4c)![](https://img.shields.io/badge/-%20-ff9e4c)![](https://img.shields.io/badge/-%20-fff14c)![](https://img.shields.io/badge/-%20-ff9e4c)![](https://img.shields.io/badge/-%20-4cd5ff)![](https://img.shields.io/badge/-%20-4cd5ff)![](https://img.shields.io/badge/-%20-4cff83)![](https://img.shields.io/badge/-%20-67ff4c)![](https://img.shields.io/badge/-%20-fff14c)

A house setup built on [EchoMuse](https://github.com/wilbowes/EchoMuse): old
Echo Dots (2nd gen) become Home Assistant voice satellites that never talk to
Amazon.

Everything outside this folder is upstream EchoMuse, kept in step every night
by `.github/workflows/sync-upstream.yml`. Changes to EchoMuse itself go
upstream as pull requests rather than being edited here.

## What lives here

| Part | What it does | State |
|---|---|---|
| Voice host | Home Assistant OS (VirtualBox VM) with Whisper, Piper and Ollama | running |
| Workflow bridge | Read-only job status from the home PCs; Home Assistant reads it | planned |
| Job alerts | A finished or failed job is spoken on the Dots | planned |
| Workflow questions | "How's the sim going?", "Anything failed?" | planned |
| Music | Music Assistant with Spotify; each Dot is a speaker | planned |
| "Ask Claude" | The local model answers by default; Claude only on request | planned |

## Network

- Dots: their own WPA2-PSK (AES) Wi-Fi network. The Dot 2 cannot join WPA3,
  and crashes on WPA/TKIP-only networks.
- Each Dot gets a fixed address, so Home Assistant can add it by IP when
  discovery does not cross networks.
