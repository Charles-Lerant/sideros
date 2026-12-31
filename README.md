# Sideros Hybrid C2 (v5.2)

**Sideros Hybrid** is a minimalist, stable Command and Control (C2) framework designed for red-team labs and security research. It uses **AES-256-CBC** for all C2 communications (random IV + PKCS7 padding), with a pure-Python AES implementation on the agent side so the embeddable payload has no external dependencies.

---

## How It Works: The "LotL" Approach

Sideros uses a Living-off-the-Land strategy. Instead of relying on a pre-installed Python environment on the target, the framework bundles a portable, minimal Python interpreter.

- **Transport:** All JSON-based beacons and tasking are encrypted with **AES-256-CBC**. A fresh 32-byte key is generated at build time and written to `secret.key`. Traffic format is `base64(IV || ciphertext)`.
- **Agent crypto:** Pure-Python AES (embedded) — works inside the embeddable Python package with no extra libraries.
- **C2 crypto:** Uses the `cryptography` library (standard on Kali).
- **Persistence-Ready:** The agent resides in `%LOCALAPPDATA%\Microsoft\Vault`, mimicking a standard Windows credential storage path.
- **Bootstrapping:** Utilizes Python's `sitecustomize.py` feature. When the portable `python.exe` starts, it automatically executes `sitecustomize.py`, launching the implant.

---

## Installation & Setup (Kali Linux)

### 1. Prerequisites

sudo apt update && sudo apt install python3 python3-pip python3-cryptography -y

### 2. Prepare the Environment

mkdir sideros-hybrid && cd sideros-hybrid

Ensure your script files are named:
- sideros_builder.py
- sideros_core.py
- sideros_c2.py

chmod +x *.py

---

## Operational Workflow

### Step 1: Generate the Build

python3 sideros_builder.py

- Artifacts Created: dist/sideros_payload.zip (The portable implant)
- Key Created: secret.key (Used by the C2 to encrypt/decrypt traffic)

### Step 2: Host the Payload

cd dist
python3 -m http.server 80

### Step 3: Launch the C2 Listener

sudo python3 sideros_c2.py

Note: Port 443 requires root (or change C2_PORT in both the agent and C2 to a high port such as 8443).

### Step 4: Deploy the Dropper

Copy the PowerShell dropper printed by the builder and run it on the target Windows machine. The dropper is "Re-run Proof" — it kills old sessions and cleans previous files before starting the new agent.

You should see a check-in within ~10 seconds:
[*] New Agent Check-in: SID_xxxx (username)

---

## C2 Interaction Menu

| Command          | Description                                              |
|------------------|----------------------------------------------------------|
| help             | Displays the help menu.                                  |
| list             | Lists all active beacons by their unique ID.             |
| interact <ID>    | Switches focus to a specific agent for tasking.          |
| back             | Returns to the main menu.                                |
| exit             | Safely shuts down the C2 server.                         |
| <Any String>     | While interacting, any text is sent as a shell command.  |

---

## Security Features

- **AES-256-CBC:** Random 16-byte IV per message, PKCS7 padding. Agent uses pure-Python AES; C2 uses the cryptography library. Both sides are compatible.
- **Key Syncing:** C2 and agent are decoupled. The C2 reads the key from secret.key, allowing agent rebuilds without changing C2 code.
- **Silent Execution:** No error logs are written to the target disk.
- **Console Hiding:** The agent uses ShowWindow native calls to remain invisible to the user.
- **Auto-Cleanup:** The dropper cleans the deployment directory to avoid forensic leftover from old builds.

---

## Disclaimer

Educational purposes only. Sideros Hybrid is intended for authorized penetration testing and security research within controlled lab environments. Unauthorized use is strictly prohibited.
