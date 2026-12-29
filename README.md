# IA maison — a sovereign multi-LLM gateway for a household

🇬🇧 English · [🇫🇷 Français](README.fr.md)

> One chat interface, three model lanes chosen by data sensitivity, capped budgets, no service exposed to the internet.
> Self-hosted on consumer hardware: a NAS and a personal computer.

## Why

1. **Autonomy**: depend on no single AI provider, and switch models without switching tools.
2. **Data security**: sensitive data never leaves the home. Everything else goes to the right provider, under explicit rules.

## Architecture

```
Household devices
   │  encrypted private network (mesh VPN), no open ports
   ▼
┌──────────── NAS (isolated containers) ──────────┐
│  Chat interface  ──►  LLM gateway                │
│  (Open WebUI)         (Bifrost: virtual keys,    │
│                        budgets, logs)            │
└───────────────────────┬─────────────────────────┘
       ┌────────────────┼────────────────┐
       ▼                ▼                ▼
   LOCAL            EUROPE            GLOBAL
   open model       EU host           international
   on a household   (API)             provider (API)
   computer
```

| Lane | Where the computation runs | Used for | Cost |
|---|---|---|---|
| Local | a household computer | health, personal documents, background tasks | none |
| Europe | a European host | everyday text without sensitive data | low |
| Global | an international provider | complex work, no personal data | capped |

**Usage rule**: a sensitive conversation never changes lanes. Switching models mid-conversation sends the whole history to the new model, so to change lanes you open a new conversation.

## Principles

1. **People first**.
2. **Open source first**.
3. **Don't build what already exists**: the gateway is existing software, not home-grown code.
4. **Defence in depth**: several independent safeguards rather than a single one.

## Technical choices

| Need | Choice | Ruled out, and why |
|---|---|---|
| Interface | Open WebUI | alternatives less suited to multi-account family use |
| Gateway | Bifrost | LiteLLM: security incidents in its release pipeline; home-built gateway: unnecessary |
| Remote access | Mesh VPN (Tailscale), services published **only** on the private network | a third-party tunnel that decrypts traffic; opening ports: excluded |
| Hosting | Household NAS | rented server: conversation history would be stored outside the home |
| Local model | Ollama on a household computer | on the NAS: not enough compute |
| Europe lane | European host of open-model APIs | direct calls to a non-EU provider |

## Security

See [`SECURITY.md`](SECURITY.md) for the full threat model ([français](SECURITY.fr.md)).

| Risk | Measure |
|---|---|
| Access from the internet | No open ports; services are published on the private network only |
| Access from the local network | Container ports bound to loopback only; the local model listens only on the private-network interface |
| Local model has no authentication | VPN access rule (only the NAS can reach it) + the computer's firewall |
| Unauthorised use of the gateway | Authentication required on every model call (virtual key) |
| Runaway spending | Monthly budgets per key and per provider, plus a limit with each provider |
| Provider keys leaking | They stay in the gateway; applications only get revocable virtual keys |
| Sensitive data sent to generate a title | The interface's background tasks use the Local lane |
| Unwanted accounts | Open sign-up disabled |
| Booby-trapped or breaking update | Pinned versions, manual updates after a backup and a read of the release notes |
| Compromised container | Isolated container network; NAS firewall rule limited to the project's network |
| Secrets | Never in the repository; kept in a password manager |

## Deployment (summary)

Values (versions, ports, addresses) are deliberately absent: they are set in a local `.env` file that is never published.

1. **NAS**: see [`deploy/`](deploy/). Create the data folders with the owner the gateway image expects, fill in `.env`, run `docker compose up -d`, publish both services on the private network only, then check that no port is bound to any interface other than loopback.
2. **Gateway**:
   - require a virtual key on every call;
   - declare the three providers (the local provider requires allowing private addresses);
   - create one virtual key per application, with its allowed models and a budget.
3. **Interface**:
   - connect to the gateway with the virtual key;
   - set the local model as the task model;
   - disable open sign-up.
4. **Local computer (macOS)**: service template in [`mac/`](mac/).
   1. Stop the Ollama app from launching at login (it would start its own instance on loopback).
   2. Copy the service template into `~/Library/LaunchAgents/`, fill in the values, then load it with `launchctl load`.
   3. Allow the `ollama` binary itself, not just the app, in the macOS firewall (`socketfilterfw --add` then `--unblockapp`).
   4. Check with `lsof` that the model listens only on the private-network address.
   5. Prevent sleep when the computer is on mains power.

   To roll back: `launchctl unload`, then delete the file.

## Roadmap

- [ ] Tighten VPN access rules between the two accounts
- [ ] Private conversations between users
- [ ] Document processing (embeddings) by the local model
- [ ] Pseudonymisation before the external lanes

## Licence

MIT.
