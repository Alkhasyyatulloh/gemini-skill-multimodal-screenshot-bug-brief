# Multimodal Screenshot Bug Brief for Gemini

A multimodal screenshot bug brief skill for Gemini that turns screenshots into a clear, reproducible bug report.

This multimodal screenshot bug brief is for creators and builders who use Gemini and need a repeatable workflow instead of a one-off prompt. It solves this problem: Bug reports say 'it looks broken' with a screenshot nobody can act on.

**Platform:** for Gemini  
**Tier:** Basic (Biasa)

> Independent project for Gemini. Not official and not endorsed by Gemini.

## What it produces

A bug brief: what is visible, expected vs actual, reproduction steps, severity, and missing info.

## Install

To install this multimodal screenshot bug brief: paste `GEM.md` as the system instruction when creating a Gem for Gemini, or as the first instruction in a Gemini chat, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (screenshot(s); what you expected; device, browser, app version if known), then ask it to run the multimodal screenshot bug brief workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Checkout button cut off.

Output (shortened):

> Visible evidence, steps, severity.

See `examples.md` for three worked examples.

## Guardrails

- Redact personal data, tokens, and faces before sharing screenshots.
- Do not claim a root cause from a screenshot alone.

## FAQ

**Is this multimodal screenshot bug brief official?** No. It is an independent, MIT-licensed skill for Gemini, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Agent Memory Handoff File AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-agent-memory-handoff-file)
- [Voice Computer Use Task Brief for Grok](https://github.com/Alkhasyyatulloh/grok-skill-voice-computer-use-task-brief)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
