# Paul Neumann

I build tools for small newsrooms and for working with language models where accuracy matters: things that check before they publish, and AI output that has to show its sources.

## Projects

**[newsroom-kit](https://github.com/Paulneumanndev/newsroom-kit)**: turns a published article into a newsletter and community post drafts. Blocks the send on broken merge tags, a missing unsubscribe link, third-party images or Google Fonts. Optional Claude drafting where every quote is checked against the article. Python, MIT.

**[misquote](https://github.com/Paulneumanndev/misquote)**: checks every quotation in a text word for word against its sources and flags altered, invented or misattributed quotes. Also checks names and titles, and whether a linked page says what the text claims. CLI, GitHub Action and an eval mode that measures how often a model misquotes. Python, no dependencies, MIT.

**[numcheck](https://github.com/Paulneumanndev/numcheck)**: checks every figure in a text (amounts, percentages, counts, years) against its sources, allowing for rounding and hedges. English and German number formats, eval mode, GitHub Action. Python, no dependencies, MIT.

**[factdiff](https://github.com/Paulneumanndev/factdiff)**: compares two versions of a text and lists only the facts that changed: figures, quotes, names, negations. For checking AI edits and rewrites. Python, no dependencies, MIT.

**[datecheck](https://github.com/Paulneumanndev/datecheck)**: finds wrong weekdays, impossible dates, and ages or intervals that do not add up. English and German, GitHub Action. Python, no dependencies, MIT.

**[factcheck-mcp](https://github.com/Paulneumanndev/factcheck-mcp)**: an MCP server that puts these checks into Claude and other AI assistants, so they can check their own draft against the sources before they answer. Python, MIT.

**[quietedit](https://github.com/Paulneumanndev/quietedit)**: watches official web pages and reports the facts that change after publication. [See what it found](https://paulneumanndev.github.io/quietedit/). Runs on GitHub Actions, no server. Python, MIT.

**[groundbench](https://github.com/Paulneumanndev/groundbench)**: a small, reproducible benchmark of how often language models misquote sources, credit the wrong speaker or invent figures when they write from press releases and transcripts. Scored with misquote and numcheck, no model as judge. Python, MIT.

## Interests

LLM applications and evaluation, editorial workflows, privacy by default (GDPR), email that renders everywhere.
