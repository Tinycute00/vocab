# vocab

An agent skill that guides AI coding and product agents to identify the relevant professional domain(s) and align on canonical terminology and methods *before* designing, coding, or verifying—without hardcoding static word lists into the prompt.

## Install

Clone directly into your agent skills directory:

```bash
git clone https://github.com/undefined.git ~/.agents/skills/vocab
```

## How It Works

Instead of bloating context with giant static glossaries, `SKILL.md` instructs the agent to:

1. Identify the professional domain(s) behind the user's plain-language description.
2. Proactively retrieve the canonical terms and methods for that exact scenario.
3. Align on the 2–6 highest-relevance terms with the user so they don't have to repeat context.
4. Turn each aligned term into concrete implementation and verification criteria.

## License

MIT
