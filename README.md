# Obsidian Skills

A collection of Claude Skills for creating and editing Obsidian vault files including Markdown, Bases, and Canvas.

## Skills

This plugin includes three skills:

- **obsidian-markdown** - Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-specific syntax
- **obsidian-bases** - Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries
- **json-canvas** - Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections

## Installation

1. Navigate to the `.claude` folder in your Obsidian vault root
2. Copy the entire `obsidian` plugin directory to `.claude/`
3. Restart Claude Code or reload the plugin directory

The plugin should now be available automatically when working with Obsidian files.

## Usage

These skills activate automatically based on context:

- **Markdown files (.md)** - When working with `.md` files in an Obsidian vault, or when you mention wikilinks, callouts, frontmatter, tags, embeds, or Obsidian notes
- **Base files (.base)** - When working with `.base` files, creating database-like views of notes, or when you mention Bases, table views, card views, filters, or formulas
- **Canvas files (.canvas)** - When working with `.canvas` files, creating visual canvases, mind maps, flowcharts, or when you mention Canvas files

## Documentation

Each skill includes comprehensive documentation with examples:

- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown)
- [Obsidian Bases Syntax](https://help.obsidian.md/bases/syntax)
- [JSON Canvas Spec](https://jsoncanvas.org/spec/1.0/)

## License

MIT
