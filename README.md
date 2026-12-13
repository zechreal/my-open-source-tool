# robloxskill

> Open-source AI agent skills and structured Luau engineering guidelines for building scalable, secure, and production-ready Roblox experiences.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Domain: Roblox / Luau](https://img.shields.io/badge/Domain-Roblox%20%2F%20Luau-00A2FF.svg)](https://luau-lang.org/)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/KULLANICI_ADIN/robloxskill/graphs/commit-activity)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/KULLANICI_ADIN/robloxskill/pulls)

## Overview

General-purpose AI coding agents often generate outdated Roblox Lua patterns, insecure `RemoteEvent` handlers, or unoptimized loops. **robloxskill** provides modular, plug-and-play `SKILL.md` definitions that teach AI coding assistants (Codex, Claude Code, Cursor, etc.) modern Luau typing, client-server security, and Rojo project conventions.

## Included Skills

- **`roblox-luau-architecture`**: Enforces strict Luau type annotations, modular `ReplicatedStorage` / `ServerScriptService` separation, and Rojo-compatible file layouts.
- **`roblox-datastore-security`**: Guides AI agents to implement server-side sanity checks, rate limiting, and safe session-locking patterns for `DataStoreService`.
- **`roblox-ui-animation`**: Provides best practices for `TweenService` lifecycle cleanup, responsive UI scaling, and memory-leak prevention.

## Usage

Clone this repository or copy any skill folder into your AI agent's skills directory:

```bash
git clone [https://github.com/KULLANICI_ADIN/robloxskill.git](https://github.com/KULLANICI_ADIN/robloxskill.git)
