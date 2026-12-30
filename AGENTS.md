# AGENTS.md

- Scan the URL provided or GitHub Issue for any relevant information
- Extract hostname and verify that the NTS server is reachable via NTS and NTP using ./scripts/ntsCheck.sh
- Place new entry in the proper location in nts-sources.yml by alphabetical country
- Keep notes in nts-sources.yml concise: write "IPv4 & IPv6" (not "IPv4 and IPv6"), and just "IPv4" or "IPv6" (never "IPv4 only" or "IPv6 only")
- Do not make direct changes to README.md, chrony.conf and ntp.toml. Run ./scripts/ntsServerConverter.py to update after changes to nts-sources.yml are completed
