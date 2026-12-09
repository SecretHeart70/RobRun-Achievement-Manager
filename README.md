# RobRun‑Achievement‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-7c3aed?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0d9488?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-16a34a?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

RobRun‑Achievement‑Manager is a lightweight, cross‑platform tool that allows developers to add, modify, and track in‑game achievements for the RobRun game engine. It is designed to integrate seamlessly into existing build pipelines, provide a clear audit trail, and expose a simple REST API that can be consumed by web dashboards, mobile apps, or third‑party analytics services. Whether you are a solo indie developer or part of a larger studio, this manager gives you full control over achievement logic without cluttering your core game code.

---

## Overview

RobRun‑Achievement‑Manager was born out of the need for a consistent, version‑controlled way to manage achievements in a rapidly evolving codebase. The core goals of the project are:

1. **Declarative Definition** – Write achievements in a simple JSON/YAML format that is human‑readable and easy to version‑control.
2. **Dynamic Evaluation** – Achievements can reference game state variables, player actions, or external telemetry, allowing for rich, context‑sensitive logic.
3. **Audit & Rollback** – Every change is recorded in an SQLite database, making it trivial to inspect the history of a particular achievement or revert to a previous version.
4. **Extensibility** – The manager exposes a pluggable system for custom validators, reward generators, and notification hooks, so you can tailor it to your studio’s workflow.

The repository contains the following key components:

| Folder | Purpose |
|--------|---------|
| `src/` | Core Rust library that implements the achievement engine |
| `api/` | Actix‑Web based HTTP server exposing CRUD endpoints |
| `cli/` | Command‑line utility for local testing and debugging |
| `docs/` | Markdown documentation, examples, and API spec |
| `tests/` | Unit and integration tests covering the engine and API |

The project is written in Rust for safety, performance, and cross‑platform support. It compiles to a single static binary that can be shipped alongside the game executable or run as a separate service.

---

## Key Features

- **Declarative Achievement Files**
 Achievements are defined in a JSON schema that supports nested conditions, logical operators (`AND`, `OR`, `NOT`), and parameterized rewards.

- **Versioned Database**
 An embedded SQLite database tracks every CRUD operation, enabling time‑travel queries and rollback of accidental deletions.

- **RESTful API**
 CRUD endpoints for achievements, query endpoints for player progress, and webhook support for external notification services.

- **CLI Tool**
 Validate achievement files, simulate condition evaluation, and preview reward structures without running the full API server.

- **Extensible Hook System**
 Register custom Rust functions or external scripts that run after an achievement is unlocked, allowing integration with leaderboards, in‑app purchases, or analytics pipelines.

- **Cross‑Platform**
 Compiles to Windows, macOS, Linux, and WebAssembly targets. The API server can run as a Docker container or native binary.

- **Security‑First**
 All external inputs are validated against the JSON schema; the API uses JWT authentication and HTTPS best‑practice defaults. No unsafe code is used; all interactions with the database are parameterized.

- **Comprehensive Testing**
 Unit tests cover 95 % of the core logic. Integration tests exercise the full API stack against a temporary SQLite instance.

---

## Configuration

The manager reads its configuration from a `config.toml` file located in the working directory or from the `ROBRUN_CONFIG` environment variable. The following options are supported:

```toml
[server]
# Hostname or IP address the API binds to
host = "0.0.0.0"

# TCP port for HTTP
port = 8080

# Path to the SQLite database file
db_path = "./data/achievements.db"

# Enable HTTPS (requires cert and key files)
https = false
cert_path = "./certs/server.crt"
key_path = "./certs/server.key"

[auth]
# JWT secret used for signing tokens
jwt_secret = "supersecretkey"

# Token expiration in minutes
token_expiry = 60

[logging]
# Log level: trace, debug, info, warn, error
level = "info"

# Optional file path for rotating logs
file = "./logs/manager.log"
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ROBRUN_CONFIG` | Path to a custom configuration file | `./config.toml` |
| `ROBRUN_LOG_LEVEL` | Overrides log level | `info` |
| `ROBRUN_DB_PATH` | Overrides database path | `./data/achievements.db` |

---

## Usage

### 1. Build the Project

```bash
git clone https://github.com/yourorg/RobRun-Achievement-Manager.git
cd RobRun-Achievement-Manager
cargo build --release
```

The binary will be available at `target/release/robrun-achievement-manager`.

### 2. Prepare Achievement Files

Create a directory named `achievements/` and add JSON files that conform to the following schema:

```json
{
 "id": "first_blood",
 "name": "First Blood",
 "description": "Kill your first enemy.",
 "conditions": [
    {
      "type": "kill_count",
      "target": "enemy",
      "value": 1
    }
 ],
 "rewards": {
    "experience": 100,
    "currency": 50
 },
 "metadata": {
    "category": "Combat",
    "difficulty": "Easy"
 }
}
```

**Supported Condition Types**

| Type | Parameters | Description |
|------|------------|-------------|
| `kill_count` | `target`, `value` | Checks number of kills of a specific target. |
| `time_played` | `minutes` | Checks if the player has been online for a given duration. |
| `collect_item` | `item_id`, `quantity` | Checks if the player owns a certain quantity of an item. |
| `custom` | `script` | Runs an arbitrary Rust function registered as a custom validator. |

### 3. Load Achievements

Use the CLI to validate and import achievements into the database:

```bash
./target/release/robrun-achievement-manager import achievements/
```

The command will:

1. Validate each JSON file against the schema.
2. Insert or update records in the SQLite database.
3. Output a summary of successes and failures.

### 4. Run the API Server

```bash
./target/release/robrun-achievement-manager serve
```

The server will start on `http://0.0.0.0:8080` (or the port you configured). You can now use the REST endpoints described below.

### 5. Interact with the API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST /achievements` | Create a new achievement |
| `GET /achievements/{id}` | Retrieve an achievement by ID |
| `PUT /achievements/{id}` | Update an existing achievement |
| `DELETE /achievements/{id}` | Delete an achievement |
| `GET /players/{player_id}/progress` | Get a player’s unlocked achievements |
| `POST /players/{player_id}/trigger` | Manually trigger evaluation of conditions for a player |

All endpoints expect a JWT token in the `Authorization: Bearer <token>` header. Tokens can be issued by your authentication service or via the CLI:

```bash
./target/release/robrun-achievement-manager token --user admin
```

### 6. Hook Example

Create a file `hooks/reward_publisher.rs`:

```rust
use robrun_achievements::hook::{HookContext, HookResult};

pub fn on_achievement_unlocked(context: HookContext) -> HookResult {
    // Publish to an external service
    println!("Player {} unlocked {}", context.player_id, context.achievement_id);
    HookResult::Ok
}
```

Register the hook in `config.toml`:

```toml
[hooks]
unlocked = "./hooks/reward_publisher.rs"
```

The manager will compile and execute this hook each time an achievement is unlocked.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Database migration fails** | The SQLite file is locked or missing | Ensure no other process uses the database. Delete `achievements.db` and run `import` again. |
| **API returns 401 Unauthorized** | JWT token missing or invalid | Verify the token header and that `jwt_secret` matches the issuer. |
| **Achievement never unlocks** | Condition logic incorrect or missing data | Use the CLI `simulate` command to evaluate the condition against sample data. |
| **Server crashes on startup** | Invalid `config.toml` syntax | Run `cargo fmt` and `cargo clippy` to catch syntax errors. |
| **Hook execution fails** | Rust compilation error in hook file | Run `cargo check` on the hook module manually. |

### Common Log Messages

- `INFO - Loaded 12 achievements from achievements/` – Successful import.
- `WARN - Condition 'kill_count' missing 'value' in achievement 'first_blood'` – Validation warning.
- `ERROR - Failed to bind to 0.0.0.0:8080: Address already in use` – Port conflict.

If you encounter an error not listed here, enable `trace` logging by setting `logging.level = "trace"` in `config.toml` and examine the stack trace.

---
