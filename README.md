# rekis

rekis is a TypeScript tool that checks .json files for comments and trailing commas and prints a short report you can diff in CI.

This is a strict JSON linter that detects comments and trailing commas in .json files, which strict JSON parsers reject.

Scans .json files for // and /* */ comments, trailing commas before } or ], and a byte order mark, which strict JSON parsers reject.

## Install

Clone `https://github.com/gomyx/rekis` and run the tool from that folder. It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.json
```

Pass several files at once, or `-` to read standard input. To call it from your own code, import `check` from `index.ts`: `check(text)` returns an array of `{ line, message }` objects.

Validate your .json files before a commit, and each offending comment or comma is printed with its file and line.

## What it checks

It checks for two common mistakes that often slip into hand edited config files and then cause parse errors when a strict parser reads them.

- A `//` or `/* */` comment outside a string.
- A comma followed only by whitespace or comments before `}` or `]`.
- A UTF-8 byte order mark at the start of the file.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.json` file in this repository prints:

- `sample.json:2: // comment; strict JSON has no comments`
- `sample.json:4: trailing comma before ]`
- `sample.json:5: trailing comma before }`

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when rekis finds comments and trailing commas in your .json files, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. rekis only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

RFC 8259 JSON has no comments and no trailing commas. JSON.parse in JavaScript and json.loads in Python both reject them. Editors that accept JSONC, such as VS Code for its settings files, make it easy to add both. RFC 8259 says a JSON text sent between systems must not start with a byte order mark.

## Limitations

It reports these three problems only; for other syntax errors, run a JSON parser.

## License

MIT. See [LICENSE](LICENSE).
