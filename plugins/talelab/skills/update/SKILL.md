---
name: update
description: Check which version of the TaleLab plugin is installed and bring it up to date. Use when the person asks which TaleLab version they have, wants an update, or TaleLab's server says that a newer version is out.
---

# Update TaleLab

This is version **1.0.5** of the plugin. Do the steps yourself; the person has nothing to type.

1. **Find the newest version**: `curl -fsSL https://studio.talelab.ai/install.md | grep -m1 "newest version"`
2. **The same version**: say that TaleLab is up to date and which version it is. Stop here.
3. **An older one**: update it. The sign-in stays.

   Claude Code:

   ```bash
   claude plugin marketplace update talelab
   claude plugin update talelab@talelab
   ```

   Codex, outside the sandbox:

   ```bash
   codex plugin marketplace upgrade talelab
   codex plugin add talelab@talelab
   ```

   In any other app, or when a command fails, read https://studio.talelab.ai/install.md and do its steps. They also cover a plugin that was installed from a folder, and a sign-in that is gone.
4. **Say what changed**: the version that was there and the one that is there now. The Claude desktop app takes it over when your turn ends, Claude Code in a terminal after `/reload-plugins`, Codex in the next conversation. Then go on with what the person wanted.
