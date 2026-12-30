# TaleLab plugin

Make short dramas on your [TaleLab](https://www.talelab.ai) canvas from Claude Code or Codex. See [what is in the plugin](plugins/talelab/README.md).

## Install

The old studio.talelab.ai address redirects to www.talelab.ai, including API and OAuth requests. Update the plugin or set your existing MCP server to `https://www.talelab.ai/api/mcp` directly. Sign in on www if prompted and check that your assistant can list the TaleLab tools. Never copy credentials between hosts.

Send this to Claude Code or Codex, and it does the rest:

> Follow https://www.talelab.ai/install.md to connect TaleLab for me.

Or by hand. Claude Code:

```
/plugin install talelab --marketplace AIDramaIP/talelab-plugin
```

Then type `/reload-plugins`, open `/mcp`, choose talelab and sign in.

Codex:

```bash
codex plugin marketplace add AIDramaIP/talelab-plugin
codex plugin add talelab@talelab
codex mcp login talelab
```

In the Codex desktop app, sign in with `codex -c features.secret_auth_storage=true mcp login talelab` instead: the app keeps its sign-ins apart from the terminal's.

Then start a new conversation and say "Try TaleLab".

## License

[MIT](LICENSE). The license covers the files in this repository. TaleLab itself is a service with its own [terms](https://www.talelab.ai/terms).
