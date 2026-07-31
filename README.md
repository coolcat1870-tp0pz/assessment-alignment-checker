# Assessment Alignment Checker

## Features

- Maps objectives to tasks, responses, and scoring criteria.
- Detects construct mismatch, missing evidence, ambiguity, and unnecessary burden.
- Separates formative checks from summative decisions.
- Returns a minimal repair and human-review flags.

## Install

```bash
npx skills add <github-user>/<repo> --skill assessment-alignment-checker
```

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `scope` | item · assignment · course | `assignment` |
| `decision` | formative · summative · mixed | `mixed` |

## Limits

Do not claim psychometric validity without response data. Attendance, completion, and
participation are not interchangeable with mastery evidence.

中文：[完整中文说明](./README.zh.md)

## Demo

See [samples/demo.md](./samples/demo.md).

## License

MIT. See [LICENSE](./LICENSE).
