# AGENTS.md

## Development

- Read [README.md](README.md), [SECURITY.md](SECURITY.md) and [the security baseline](docs/security-baseline.md) before changing installation, networking or recovery.
- Run `python scripts/source_manifest.py --check`, `python -m unittest discover -s tests -v`, `bash -n tailscale-setup.sh` and ShellCheck where available. Follow the static checks and runtime artifact checks in the CI workflows.
- Use isolated fixtures. Real installation, node enrollment, Tailnet changes and recovery operations require separate authorization.

## Code Review Rules

- Preserve installation and update integrity, verified provenance, restrictive permissions and safe rollback. Treat package and Tailscale binary versions independently.
- Validate SSH/CLI arguments, network destinations, local paths and proxy inputs; protect auth callback secrets and Tailscale state. Loopback binding alone does not establish isolation.
- Keep daemon/socket ownership, service lifecycle and existing connectivity intact on failure. Test partial-install, upgrade and recovery paths offline.
- Report vulnerabilities through the private route in SECURITY.md. Do not include live credentials, private state or raw logs.

Verify the latest PR HEAD's required checks and applicable reviews before merging.
