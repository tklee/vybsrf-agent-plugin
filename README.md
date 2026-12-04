# VYBSRF for agents

Mood boards for you and your agents. Save visual references with a note on why, recall them in later sessions, and turn a board into a brief for image and video tools.

This plugin connects your agent to VYBSRF's MCP server (`https://vybsrf.com/mcp`) and adds one skill, **vybsrf-board-brief**, that turns a board into words an image or video tool can follow.

## Install

- **Cursor / Grok Build:** install "vybsrf" from the marketplace, or add this repository as a plugin.
- **Claude Code:** `/plugin install` from this repository, or add the server yourself: `claude mcp add --transport http vybsrf https://vybsrf.com/mcp`.
- **Any MCP client:** add `https://vybsrf.com/mcp` as a remote (Streamable HTTP) server.

The first call opens VYBSRF's sign-in in your browser (OAuth). No API key goes in this repository or in your config.

## What your agent can do

- **Boards:** list your boards, recall a board's catches (newest first, or by a word in a title or note), create a board.
- **Save:** save a page or picture from the web to a board with a note on why (`collect_reference`), or a picture you own.
- **Look:** look at a saved picture, or a picture from the feed, before judging it.
- **Discover:** browse VYBSRF's feed of museum works and pixel art, and pictures picked by curators you follow.
- **Brief (the skill):** read a board and write a brief traced to its pictures.

## Your pictures and others'

- Boards start private. Agents can't publish on their own.
- Every picture keeps its credit, licence and source; the skill passes them on.
- Saving a reference doesn't give anyone rights to the picture. The skill gives image and video tools words, not strangers' pictures.
- Nobody can pay to put a picture in front of an agent.

## Links

- Site: https://vybsrf.com · Agents: https://vybsrf.com/agents
- Privacy: https://vybsrf.com/legal/privacy · Terms: https://vybsrf.com/legal/terms
- Support: support@vybsrf.com

VYBSRF is not affiliated with Anthropic, Anysphere (Cursor), Google, OpenAI or xAI.

## License

MIT for the contents of this repository. Pictures on VYBSRF keep their own licences.
