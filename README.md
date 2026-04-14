# edgespark-quick

A Claude Code skill for one-shot scaffolding of **any** [EdgeSpark](https://edgespark.app) application.

Answer 4 questions, get a fully deployed app with:
- Distinctive visual identity (auto-inferred from your product description)
- Admin dashboard at `/admin` with pre-seeded credentials
- Public registration locked down
- Live deployment on EdgeSpark

Works for SaaS, dashboards, internal tools, content sites, AI apps, marketing sites, waitlists -- anything.

## Install

```bash
claude skill install Younginspace/edgespark-quick
```

## Usage

In Claude Code, run:

```
/edgespark-quick
```

Or just say:

> "用 edgespark 做一个 xxx"
> "edgespark quick"

## How it works

1. **Intake** -- 4 questions (product name, what it does, admin credentials, optional visual hint)
2. **Visual thesis** -- auto-derives art direction from your product context
3. **Scaffold** -- `edgespark init`, schema, APIs, frontend pages, admin dashboard
4. **Two-phase deploy** -- deploy with signup open, seed admin account, lock down, redeploy

## Dependencies

This skill orchestrates two other EdgeSpark skills:
- `edgespark:edgespark-frontend-design` -- visual layer
- `edgespark:building-edgespark-apps` -- EdgeSpark mechanics (CLI, types, db, auth, deploy)

## License

MIT
