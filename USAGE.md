# Using riwod

This usage guide shows how to run riwod on HTML pages, from a one-off iframe sandbox check to a step in a CI job.

```sh
npx riwod sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |
