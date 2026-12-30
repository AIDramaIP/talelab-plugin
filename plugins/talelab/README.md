# TaleLab

Make short dramas on your TaleLab canvas by asking your assistant: write the story, plan the shots, make the pictures and videos, film a few seconds again, cut the episode and export it. You watch it happen in TaleLab Studio, and every change can be undone.

In Codex, changes that one word takes back again (writing the story, changing cards, the cut, undo) are made without a question each time. Everything that uses credits or deletes a project still asks. Your own settings in Codex win over this.

## What is in it

- The skill `talelab`, which tells the assistant how TaleLab's tools work together.
- The skill `improve`, with which it looks through a project and says what would make it better: a few changes, the most valuable first, and which of them are free.
- The skill `update`, with which it checks its own version and brings itself up to date.
- The address of TaleLab's MCP server, `https://www.talelab.ai/api/mcp`.

There are no hooks, no scripts and no local programs.

## What it connects to

Only TaleLab's MCP server. You sign in to TaleLab in your browser and allow access; no key is stored in this plugin. The assistant can then read and change the TaleLab projects you can open. What it sends there is what the work needs, such as the text it writes for you or a file you ask it to upload. You can disconnect it at any time at https://www.talelab.ai/connect.

Reading, writing and editing are free. Pictures, videos and text that TaleLab writes use the credits of your TaleLab account, and you see the price before anything starts.

## Install

```
/plugin install talelab --marketplace AIDramaIP/talelab-plugin
```

## Try

- "Show me how TaleLab works in a new project"
- "Write me a one-minute short drama"
- "Draw a lead character. Tell me the price first."

Once you have an episode:

- "What would make this film better?"
- "Tidy up the canvas I have open"
- "Is my TaleLab plugin up to date?"
- "The hand looks wrong at 0:07. Film just that moment again."

[Privacy](https://www.talelab.ai/privacy) · [Terms](https://www.talelab.ai/terms) · info@talelab.ai
