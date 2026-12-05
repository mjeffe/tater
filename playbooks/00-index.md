# Playbooks

Agent-executable setup instructions for the tater media center.

These playbooks describe the target state of the machine as it is today.
They are meant to be read and executed by an AI coding agent, not run as
shell scripts. Each playbook states a goal, the constraints that matter,
reference commands, and how to verify the result.

## How To Use

- Read this file first. It holds the global constraints and the reading
  order.
- Work through the playbooks in numeric order on a fresh machine.
- Reference commands are known-good but illustrative. Package names and
  versions change between Debian releases, so an agent should confirm
  current names with apt or dpkg before installing or purging.
- Do not add branching or alternatives inside a playbook. A playbook
  describes one target state. Future ideas and alternatives belong in
  docs/roadmap.md.
- When the machine changes, update the relevant playbook in the same
  commit as the change. The playbooks should always match reality.
- To compare the machine against the playbooks, follow the audit,
  apply, adopt procedure in reconcile.md.

## Vocabulary

Three one-way verbs describe every reconciliation action.

- audit: read-only comparison of the machine against the playbooks.
  Produces a report and changes nothing.
- apply: make the machine match a playbook. The playbook does not change.
- adopt: make a playbook match the machine. The machine does not change.

These are defined here and used in every playbook and in reconcile.md.

## Global Constraints

These apply to every playbook. Re-read them before each step.

- Storage: 14.7GB internal eMMC, about 5GB free. Check `df -h /` before
  installing anything. Media files live on external USB, never on the
  internal drive.
- CPU: Intel Celeron N3060, 2 cores, 1.60GHz. Offload video to VA-API
  hardware decode whenever possible.
- RAM: 4GB soldered. Avoid memory-heavy daemons.
- GPU decode: H.264 (all profiles) and H.265/HEVC Main only. No VP9, no
  H.265 Main10. Those software-decode and are too slow for 1080p.
- Network: local network only. No internet-facing SSH or services.

## Machine Identity

- Hostname: mediaman
- User: mjeffe
- OS: Debian 13 "Trixie", x86_64
- Desktop: LXQt on Openbox
- Display manager: SDDM

## Reading Order

- 00-index.md - this file
- reconcile.md - audit, apply, adopt procedure
- 01-base-system.md - fresh Debian install, user, locale, disk layout
- 02-desktop.md - purge GNOME, install LXQt on Openbox with SDDM
- 03-ssh-and-firewall.md - SSH restricted to local network, UFW
- 04-media.md - VLC, mpv, VA-API, USB media drive, audio routing
- 05-browser.md - Firefox ESR, ad blocking, hardware video decode
- 06-user-config.md - gnome-keyring, QTerminal shortcuts, daily-use details

## Relationship To scripts/

- scripts/ holds machine-specific, repeatable utility scripts generated
  by an agent. It is gitignored except for .gitkeep (which preserves the
  directory on clone).
- Playbooks are the source of truth. An agent reads a playbook, discovers
  the current machine state, and creates scripts under scripts/ for steps
  that need to be repeatable (e.g., display toggling, audio switching).
- One-time setup steps (package installs, config file edits) do not need
  scripts. They are executed directly by the agent from the playbook.
- scripts/ is added to PATH during machine setup so its scripts are
  available as shell commands.
- On a fresh clone, scripts/ contains only .gitkeep. The agent populates
  it during setup.
