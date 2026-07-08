# Vibio Technical Marketing Skills

This repository contains Hermes skills for Vibio technical marketing content production.

## Skills

### `material-driven-content-agent`

Produces Vibio technical marketing content from real technical work, project observations, website/SEO standards, implementation notes, and client/project metrics.

The output standard is strict: it must read like a person who just finished doing real external-trade website work and came back to explain what they found.

### `vibio-douyin-video-timeline`

Converts Vibio technical marketing material into Douyin short-video scripts using a timeline:

- first 3 seconds hook;
- 5-15 seconds retention;
- 15-60 seconds value progression;
- closing judgment;
- publishing strategy.

## Suggested Install

Copy each skill directory under `skills/vibio/` into your Hermes skills folder:

```bash
mkdir -p ~/.hermes/skills/vibio
cp -R skills/vibio/material-driven-content-agent ~/.hermes/skills/vibio/
cp -R skills/vibio/vibio-douyin-video-timeline ~/.hermes/skills/vibio/
```

Then start a new Hermes session or reload skills if your runtime supports it.

## Notes

These skills intentionally do not include private company data, client data, or absolute local paths. They define production behavior and references only.
