# Add llms.txt Skill

A Codex skill that tells agents to add or maintain a root `/llms.txt` file when working on websites.

`llms.txt` is an emerging convention for giving LLMs and agents a concise Markdown overview of a site. The primary proposal is documented at [llmstxt.org](https://llmstxt.org/).

## Install

Clone this repository, then copy the skill directory into your personal skills folder:

```sh
mkdir -p ~/.agents/skills
cp -R add-llms-txt ~/.agents/skills/add-llms-txt
```

Restart Codex or reload skills so the new skill appears in future sessions.

## Usage

Invoke explicitly:

```text
Use $add-llms-txt while updating this website.
```

The skill metadata also allows implicit use during website, web app, and documentation-site work.

## What It Does

- Adds or updates `/llms.txt`.
- Uses concise structured Markdown.
- Links to canonical public pages.
- Avoids private, draft, or unsupported content.
- Verifies the file is served or included in build output when practical.

## License

MIT
