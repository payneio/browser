# browser

Drive a web browser from the command line using natural-language instructions,
powered by [browser-use](https://github.com/browser-use/browser-use).

Give it an instruction in plain English and it automates the browser to carry
the task out. Requires an OpenAI API key (`OPENAI_API_KEY`) for the underlying
agent.

## Usage

```bash
browser "go to example.com and summarize the homepage"
```

## Install

```bash
uv tool install --editable .
```

## License

Copyright (C) 2026 Paul Payne. Licensed under the GNU AGPLv3 — see [LICENSE](LICENSE).
