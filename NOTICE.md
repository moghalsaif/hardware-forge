# Notice of modifications

This plugin is a modified version of **Physical Engineering** (0.5.0-preview.3) by Tony Loehr,
distributed in https://github.com/openai/community-plugins under `plugins/physical-engineering`
and licensed under the Apache License 2.0 (see LICENSE).

Changes made for Claude:

- Renamed the plugin to Hardware Forge so it is not confused with the upstream listing.
- Replaced the Codex manifest (`.codex-plugin/plugin.json`) with `.claude-plugin/plugin.json`.
- Removed the Codex-specific `agents/openai.yaml` skill metadata.
- Updated skill and reference wording so instructions address Claude instead of Codex, including skill
  invocation names, the `PE_PLUGIN` root lookup, and the install guide.
- Recorded-run descriptions that credit OpenAI's Codex were left as written.
- Stored the workbook template `scripts/assembly_catalog/layout.xlsx` as base64 text (`layout.xlsx.b64`) and made `build.py` decode it, so the plugin contains no binary files.
- Added a plugin-level disclosure section to the README and this notice.

Scripts, fixtures, assets and the engineering workflows are otherwise unchanged. Third-party terms are in
THIRD_PARTY_NOTICES.md. This port is not endorsed by or affiliated with the original author or OpenAI.
