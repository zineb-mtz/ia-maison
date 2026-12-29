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

## Pitfalls we hit

| Symptom | Real cause | Fix |
|---|---|---|
| The gateway restarts in a loop ("not writable") | The mounted folder is not owned by the container's user | Give the folder to the user the image expects |
| Containers resolve no names | **The NAS firewall was blocking all outbound traffic from Docker networks**: it was not DNS | Allow rule for the project's network, placed before the deny rule |
| Changing the DNS server in compose changes nothing | Same cause: nothing was getting out | First `ping` an IP address from inside a container |
| The NAS cannot reach the local computer | Devices on two VPN accounts; a shared device is quarantined (it cannot initiate connections) | Cross-sharing + outbound VPN connections enabled on the NAS |
| The local model does not answer the NAS | Service stopped with the terminal, or started by the app on loopback | Dedicated launch service + binary allowed in the firewall |
| Many tokens for few questions | Titles, tags and suggestions generated in the background | Local task model, or tasks disabled |

### VPN access rules

When the NAS and the local computer belong to two different VPN accounts, each is shared with the other. Allow only two flows:

- household devices → NAS, on the published ports only;
- NAS → local computer, on the model's port only.

Method: back up the existing policy, validate the NAS → computer flow **before** restricting, then replace the "everything to everything" rule and test again immediately. Across two accounts, which policy applies is not always obvious: only testing settles it.

## Roadmap

- [ ] Tighten VPN access rules between the two accounts
- [ ] Private conversations between users
- [ ] Document processing (embeddings) by the local model
- [ ] Pseudonymisation before the external lanes

## Licence

MIT.
