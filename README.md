# Archboard plugin for Claude

Archboard is a hosted diagram workspace for architecture, Kubernetes, C4, flowcharts, ER diagrams, mind maps and boards.
This plugin connects Claude to the Archboard MCP server, so Claude can read, create and edit diagrams on the same live
canvas your team uses. Every node has a type from a node pack, so the result stays a structured diagram that people keep
editing, not a static picture.

## What it adds

- The Archboard MCP server: tools to list, read, create and edit diagrams, add images, export PNG or SVG files, and undo
  changes made through it.
- A skill for the Archboard document format, layout rules and plan limits, so diagrams come out clean on the first try.

Sign-in uses OAuth 2.1. On the consent screen you choose which organizations and workspaces Claude can reach and whether
it may read, edit or delete there. You can change or remove that access at any time in Archboard.

An Archboard account is required. The Free plan works with the same limits as the editor.

## Links

- Website: https://getarchboard.app
- Documentation: https://getarchboard.app/docs/mcp
- Support: https://getarchboard.app/support
- Privacy policy: https://getarchboard.app/privacy
- Terms of service: https://getarchboard.app/terms

## License

MIT
