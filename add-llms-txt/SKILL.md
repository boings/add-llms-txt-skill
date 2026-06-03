---
name: add-llms-txt
description: Adds an LLM-readable /llms.txt file to websites and documentation sites. Use when creating, updating, or reviewing a website, web app, docs site, marketing site, portfolio, ecommerce site, or other public web project where LLMs should be able to understand key site content and links.
---

# Add llms.txt

## Principle

For website work, add or maintain a root `/llms.txt` file as a matter of course. Treat it as a lightweight, human-readable Markdown index for LLMs and agents, following the proposed convention at `llmstxt.org`.

Be precise: `llms.txt` is an emerging proposal/de facto convention, not a guaranteed crawler directive or SEO ranking mechanism.

## Workflow

1. Identify the public static root for the project:
   - `public/llms.txt` for many React, Vite, Next.js, Astro, and static-site projects.
   - `static/llms.txt` or framework-specific equivalents when the project uses a different convention.
   - A root-served file in the deployment config if there is no static assets folder.
2. Create or update `llms.txt` so it will be served at `https://example.com/llms.txt`.
3. Include the site name, concise description, important sections, and Markdown links to canonical pages.
4. Prefer stable public URLs or root-relative URLs.
5. Keep the file concise enough to scan quickly.
6. Verify the file is included in the build output or can be served by the local dev server.

## Format

Use structured Markdown:

```md
# Site or Product Name

> One-sentence description of the site, product, audience, or purpose.

## Summary

Brief explanation of what the site contains and what an LLM should understand first.

## Key Pages

- [Home](/): Main entry point.
- [Pricing](/pricing): Plans, limits, and billing details.
- [Docs](/docs): Product documentation and implementation guides.

## Optional

- [Blog](/blog): Background articles and announcements.
```

## Content Guidelines

- Write for factual parsing, not marketing copy.
- Link to pages that actually exist.
- Include descriptions after links when they add useful context.
- Prioritize documentation, API references, pricing, policies, contact, product pages, and other durable resources.
- Avoid secrets, private URLs, draft pages, internal admin paths, and unsupported claims.
- Update `llms.txt` when navigation, product scope, docs, pricing, or public policies change.

## Larger Sites

For documentation-heavy or content-heavy sites, consider adding:

- `llms-full.txt` with a more complete content index if the project already supports generating it.
- Markdown versions of important pages when the site generator supports them cleanly.
- A generator script only when manual maintenance would become stale quickly.

Keep the baseline `/llms.txt` useful even if those larger artifacts are absent.
