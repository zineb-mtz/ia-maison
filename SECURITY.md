# Security

🇬🇧 English · [🇫🇷 Français](SECURITY.fr.md)

## What this repository deliberately does not contain

- no secrets, keys or tokens;
- no IP addresses, hostnames or private-network names;
- no port numbers;
- no exact versions of the deployed software;
- no specific hardware model;
- no screenshots of admin interfaces.

None of this is needed to reproduce the project, but all of it would help someone target a real installation.

## Threat model (summary)

| Threat | Assumption | Protection |
|---|---|---|
| Attacker on the internet | No exposed surface | No open ports; published on the private network only |
| Malicious device on the household Wi-Fi | Possible (guests, connected objects) | Services bound to loopback; local model bound to the private network |
| Compromised device on the private network | Possible | VPN access rules kept to the strict minimum; virtual key required; the computer's firewall |
| Virtual key leak | Possible | Capped budget, immediate revocation, real keys never exposed |
| Booby-trapped container image | Possible | Pinned versions, no automatic updates, release notes read before every update |
| Sensitive data sent outside the home | Human error | Rule "a sensitive conversation never changes lanes"; background tasks run locally |

## Repository hygiene

- `.env` and `data/` excluded by `.gitignore`.
- Scan for secrets before every commit (for example `gitleaks protect --staged`).
- Turn on GitHub secret scanning and push protection.
- Two-factor authentication on the GitHub account.
- Review every file before making the repository public; never paste raw logs into issues.

## Reporting a problem

Open an issue **without** attaching logs, addresses or real configuration.
