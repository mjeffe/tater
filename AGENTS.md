# AGENTS.md

Rules and context for AI coding agents working on this project.

## WARNING: THIS REPO IS PUBLIC

Everything committed here is visible to the world. Never commit:

- Secrets of any kind (API keys, tokens, passwords, private keys)
- Machine-specific state (hostnames, IP addresses, user account names,
  hardware serial numbers, MAC addresses, exact disk layouts)
- Personal configuration details that identify a specific machine or person
- Current State sections in playbooks --- those live in STATUS.md instead

Machine state (what is installed, what has been tested, what still
needs doing) belongs in STATUS.md at the repo root. STATUS.md is
listed in .gitignore and must never be committed.

When an agent audits or applies a playbook, it updates STATUS.md.
When an agent writes a playbook or a script, it must not contain
machine-specific identifiers.

If a playbook needs to reference a specific file path, user name, or
hostname, use placeholders like <username>, <hostname>, or <media-mount>
and document the actual value in STATUS.md.

## Writing Rules

All documentation files (README.md, AGENTS.md, docs/roadmap.md,
docs/machine-summary.md, playbooks/, and any new docs) must follow
these rules:

1. Write in plain ASCII only. No Unicode characters, no em-dashes, no smart
   quotes, no fancy punctuation. Use --- for separators, not box-drawing
   characters or fancy horizontal rules.
2. When you need to rephrase something, use simple sentence structures: two
   shorter sentences joined by a period, a colon, or a comma. Avoid complex
   nested clauses that require em-dashes or semicolons.
3. Bullet points use `-` (hyphen), not Unicode bullets.
4. Code blocks and shell commands are fine as-is (they are ASCII already).
5. File paths, hostnames, and technical identifiers stay exactly as written.

## Project Context

This is a home media center project running on a repurposed ASUS Chromebook
"Kefka" with Debian 13. The machine has extremely limited resources:

- **Storage**: 14.7GB internal eMMC total. Approximately 12GB used after OS
  and apps. Always check `df -h /` before installing anything. Large packages
  or caches can fill the disk immediately.
- **CPU**: Intel Celeron N3060, dual-core, 1.60GHz. Very weak. Offload video
  decoding to VA-API hardware acceleration whenever possible.
- **RAM**: 4GB DDR3L, soldered. Not upgradeable. Be mindful of memory-heavy
  applications.
- **GPU decode limits**: H.264 (all profiles), H.265/HEVC Main only. No VP9,
  no H.265 Main10 hardware decode. 10-bit HEVC and VP9 will software-decode,
  which is too slow for 1080p on this CPU.

Media files live on an external USB drive, never on the internal eMMC.

## When Writing Scripts

1. Every script in `scripts/` should be a reference for a fresh install.
   Imagine wiping the machine and starting from a stock Debian 13 image: the
   scripts should reproduce the current state.
2. Use `set -e` at the top of shell scripts.
3. Add comments explaining what each phase does and why.
4. Avoid interactive prompts. Use `-y` flags and set defaults explicitly.
5. Test for available disk space before downloading or installing large
   packages.

## Playbooks

The `playbooks/` directory holds markdown instructions that an AI agent
reads and executes. They differ from the shell scripts in `scripts/`.

1. Playbooks are declarative and single-path. They describe the machine
   as it is today, not every option it could be. No branching for
   alternative desktops or tools.
2. Each playbook states a goal, the constraints, reference commands, and
   how to verify the result. Reference commands are illustrative, not
   gospel. Package names change between Debian releases, so an agent
   should confirm current names with apt or dpkg.
3. When the machine changes, update the relevant playbook in the same
   commit as the change.
4. Alternatives and future experiments belong in docs/roadmap.md, not in
   the playbooks.
5. Shell scripts are derived from playbooks, not the other way around.
   An agent reads a playbook, confirms current package names, then
   generates or updates the matching script in scripts/ as a repeatable
   snapshot. Scripts are disposable; the playbook is the source of truth.
6. Not every step is scriptable. Manual steps (browser extensions, router
   settings, per-drive fstab UUIDs) stay in the playbook as documented
   steps and are not forced into scripts.

## When Making Changes

1. Check current disk usage first: `df -h /`.
2. If a change needs more than 500MB of new packages, flag it clearly and
   explain the benefit vs. the space cost.
3. Prefer removing unused packages over adding new ones when space is tight.
4. Document any system-level change in the commit message and update
   `docs/machine-summary.md` if hardware or OS configuration changes.

- Local network SSH only (no internet-facing SSH)