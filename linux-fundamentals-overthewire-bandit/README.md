# Level 0

### Level 0: Initial SSH Connection to the Wargame Environment

#### Objective

Establish an encrypted Secure Shell (SSH) connection to the OverTheWire Bandit server (`bandit.labs.overthewire.org`) on custom port `2220` using the initial public credentials (`bandit0` / `bandit0`).

#### Commands Used

```bash
# Connect to the remote target over SSH on port 2220
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

_(When prompted to verify the server's host key fingerprint, type `yes`, then enter `bandit0` when prompted for the password—note that Linux terminals do not display characters while typing passwords.)_

#### Technical Breakdown

* `ssh`: Initiates an encrypted remote terminal session using asymmetric key exchange (Diffie-Hellman) to establish a symmetric session key before transmitting credentials.
* `bandit0@bandit.labs.overthewire.org`: Specifies the target username (`bandit0`) and remote hostname (`bandit.labs.overthewire.org`).
* `-p 2220`: Overrides the default SSH port (`22`) and connects on TCP port `2220`.
* Host Key Verification (`~/.ssh/known_hosts`): On first connection, SSH checks the server's public ECDSA/ED25519 host key against `~/.ssh/known_hosts` to prevent Man-in-the-Middle (MitM) spoofing attacks.

#### Security / SOC Takeaway

Monitoring SSH authentication logs (`/var/log/auth.log` or `/var/log/secure`) for `Accepted password` versus `Failed password` events—especially on non-standard ports—is a foundational detection workflow for spotting brute-force attempts and unauthorized remote access.
