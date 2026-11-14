# AI Code Reviewer

![AI Code Reviewer screenshot](docs/screenshot.png)

**Live:** https://photographicode.github.io/ai-code-reviewer/

Paste code, get a severity-ranked review from Claude: bugs, security holes, performance and quality problems, each with a line number, a plain-English explanation and a corrected snippet.

Press **Show demo review** (or open the page with `?demo`) to see a sample review without an API key.

## How it works

- One static page, no server. The official Anthropic TypeScript SDK loads in the browser.
- The code is sent with line numbers to **Claude Opus 5.5** using **structured outputs** (a JSON schema), so every finding comes back in the same shape: `severity`, `category`, `line`, `title`, `explanation`, `fix`. No fragile text parsing.
- Findings are sorted high → medium → low and rendered with HTML escaping, so reviewed code can't inject markup into the page.
- Handles refusals, cut-off responses, bad keys (401), rate limits (429) and API outages with clear messages.
- Server-side model fallback is on, so a declined request is retried on a suitable model automatically.

## Privacy

You bring your own Anthropic API key. It is stored only in your browser's localStorage and sent only to `api.anthropic.com`. Calling the API from a browser exposes the key to that browser, so use a key with a low spend limit.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000. Add `?selftest` to the URL and check the console for the built-in assertions.

Built by Joel Agith with AI-assisted development (Claude).
