# scope-in-tokens

**A skill that makes your AI agent size work in tokens instead of hours.** It splits a job into parts, picks the cheapest AI model that can do each part well, and names what will really slow you down.

For anyone who plans work for Claude Code, Codex, or another AI agent. (Tokens are the units AI models read, write, and charge by.)

**Why not hours?** Several agents can work at once, so hours tell you little. Tokens drive the cost. What holds you up is often a person, an outside review, or a key you don't have yet.

## Try it

You need [Node.js](https://nodejs.org) and an agent that reads skills. From your project folder:

```sh
npx skills add n8peace/scope-in-tokens
```

Then type a normal message to your agent:

```text
scope this: add email and password sign-in, plus a password reset email, to a small Next.js app that already has a Postgres database.
```

Here's part of a real answer (Claude Code, December 2026). A lane is one part of the job, M means million tokens, and "Top" and "Mid" are how strong a model the part needs. The numbers are estimates, not measurements.

> | Lane (in order) | Coding agent | Chat model |
> |---|---|---|
> | (a) Auth setup, tables, sessions, protected routes. Check: sign-up and sign-in test | 0.5M | Top 0.1M |
> | (b) Sign-up, sign-in and reset screens. Check: build and screenshots | 0.4M | Mid 0.1M |
> | (c) Reset email. Check: the link works once, then expires | 0.3M | Mid 0.05M |
> | (d) Security review: rate limits, account enumeration, cookies, token expiry | none | Top 0.15M |
> | **Total** | **1.2M** | **0.4M (Top 0.25M, Mid 0.15M)** |
>
> **Critical path**
> - Pick an email provider (such as Resend or Postmark) and get its API key.
> - Verify your sending domain in DNS. This can take from minutes to a couple of days, so start it first.

## Make it more accurate

The first estimates are rough. When work ships, the skill has your agent write the real token count next to each estimate, in a file called `scopes.jsonl`. After three jobs of the same kind, it uses that history to correct new estimates.

## Other ways to use it

- **By hand:** download this repo, then copy its `skills/scope` folder into `~/.claude/skills/` for all your projects, or `.claude/skills/` for one.
- **In any chat model:** paste the text of [`skills/scope/SKILL.md`](skills/scope/SKILL.md) above your request.

[agent-skills](https://github.com/n8peace/agent-skills) has its own version of this skill, also named `scope`. Pick this one if you only want sizing, or that one if you want the whole set. Don't install both.

## Related

- [cost-per-change](https://github.com/n8peace/cost-per-change) counts the tokens behind changes you've already shipped.
- [tokencast](https://github.com/krulewis/tokencast), by another author, also estimates token cost for planned agent work.

Something unclear or broken? [Open an issue](https://github.com/n8peace/scope-in-tokens/issues).

## License

MIT. See [LICENSE](LICENSE).
