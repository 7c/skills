# Skills

Generic, self-contained agent skills. Each skill is a single `SKILL.md` that holds everything,
code samples included, inside `<category>/<skill-name>/`.

Conventions every skill follows:

- No personal data, credentials, or hints at specific services or infrastructure.
- Validated before it is added, and extended where it was thin.
- Code samples are examples: agents write in the project's own language.
- Ends with a **Feedback** section asking agents to report issues and gaps, so the skill improves.

## Index

### Observability

| Skill | What it does |
|---|---|
| [grafana-dashboards-as-code](observability/grafana-dashboards-as-code/SKILL.md) | Generate Grafana dashboards from code on a Grafana shared by several apps: test every query, push into the app's own namespace with a guard against edits made elsewhere; PromQL patterns and how to judge a change |
