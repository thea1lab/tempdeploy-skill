# TempDeploy skill for coding agents

Ask your coding agent for a working preview link when you review a frontend change. [TempDeploy](https://tempdeploy.com/) hosts a built static site or a single HTML file for up to 24 hours for free. You can add a password before publishing and delete the preview early.

## Install in your project

Read the [skill instructions](skills/tempdeploy/SKILL.md), then run this from your project directory.

```sh
npx skills add thea1lab/tempdeploy-skill --skill tempdeploy
```

Choose your agent in the installer. See the setup guides for [Codex](https://tempdeploy.com/codex.html) and [Claude Code](https://tempdeploy.com/claude-code.html).

The skill can also use the [HTTP API](https://tempdeploy.com/openapi.json) when the CLI is unavailable. See the [Python example](https://tempdeploy.com/python-html-report.html) for a working request.

## Try it

> Use TempDeploy to preview my static build for two hours. Show me the file list and wait for my approval before uploading. Verify the page and its assets, then send me the URL and expiration time.

For a restricted review, follow the [password guide](https://tempdeploy.com/password-protected-preview.html) in your own terminal. You can change the password later. Keep the login out of chat. Anyone with a public link can view the files.

## What can I share?

- A [self-contained HTML report or prototype](https://tempdeploy.com/deploy-html.html)
- A [Vite build](https://tempdeploy.com/deploy-vite.html) or other static folder with an index.html at its root
- Up to 256 files and 8 MiB per preview

If the site runs on your laptop, see [how to share a localhost website](https://tempdeploy.com/share-localhost.html). The service runs no backend code. Keep secrets, personal data and private source files out of the upload. The [CLI](https://www.npmjs.com/package/@thea1lab/tempdeploy) saves the management credential locally. Keep that credential on the machine that created the preview.

The skill only runs free previews. Read the [agent guide](https://tempdeploy.com/ai-agent-deployments.html) for JSON output and file checks.

Made by [A1 Lab](https://thea1lab.com/). [MIT license](LICENSE).
