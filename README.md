# bifur

bifur is a command-line checker that scans HTTP response headers for unsafe CORS settings and prints one line per problem.

Reads saved HTTP response headers and reports CORS combinations that browsers reject or that leak.

## Install

```sh
git clone https://github.com/tahuq/bifur
cd bifur
```

It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.txt
```

Pass several files at once, or `-` to read standard input. From your own code:

```ts
import { readFileSync } from "node:fs";
import { check } from "./index.ts";

for (const f of check(readFileSync("sample.txt", "utf8"))) console.log(f.line, f.message);
```

## What it checks

- `Access-Control-Allow-Credentials: true` together with a wildcard `*` origin.
- A specific allowed origin sent without `Vary: Origin`, so caches can serve it to other sites.
- `Access-Control-Allow-Origin: null`, which sandboxed documents can match.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.txt` file in this repository prints:

```text
sample.txt:3: credentials allowed with a wildcard origin; browsers reject this
sample.txt:6: origin https://app.example.com is sent without Vary: Origin
sample.txt:10: Allow-Origin null can be matched by sandboxed documents
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when bifur finds unsafe CORS settings in your HTTP response headers, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. bifur only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. The null origin is sent by sandboxed iframes and local files, so allowing it is close to allowing anyone. A CORS preflight is only sent for non-simple methods or headers.

## Limitations

It reads saved headers; it does not send requests.

## License

MIT. See [LICENSE](LICENSE).
