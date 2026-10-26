# Output and Reporting

## Console output

`generate` prints a compact header (version, runtime, working directory, config path, mode), then one progress bar per stage (Connect, Entities, Custom APIs, Generate). The names of the entities / custom APIs currently in flight are shown at the end of the bar. Warnings and failures are printed as they happen; `-v` additionally prints every processed item and debug lines.

When the output is redirected or the terminal is not interactive (CI), progress bars are replaced by plain lines without ANSI codes. Icons fall back to ASCII (`+ ! x >`) when Unicode is not available.

## Summary and performance report

When the run finishes:

- **Entities** and **Custom APIs** tables with identical columns (status, name, details, retrieve ms, generate ms, files),
- a list of all warnings and failures,
- a **Performance** panel: stage durations, wall-clock time, number and total time of Dataverse requests, degree of parallelism, files and bytes written, throughput, the three slowest items, speed-up versus sequential and peak memory,
- a footer with the log path when `--log` is used.

For custom APIs the three metadata queries are shared, so their retrieve time is split evenly across the APIs.

Errors are shown as a panel with a short message and a hint (e.g. *Config not found - run `dataversegen init`*); the stack trace appears only with `-v` and is always written to the log file.

## Verbose output and log file

```powershell
dataversegen -v                     # debug lines and full stack traces on the console
dataversegen --log                  # full-detail log in ./dataversegen.log (overwritten per run)
dataversegen --log build\gen.log    # log to a custom path
```

The log always contains debug entries, full stack traces, one `started` line per entity / custom API / file, one line per Dataverse request, and the performance report as plain text. Secrets in connection strings (`ClientSecret`, `Password`, `Secret`, `Key`, `Thumbprint`) are masked on the console and in the log.

## Parallelism

```powershell
dataversegen --parallel 1      # fully sequential (diagnostics, safe fallback)
dataversegen -p 4              # four concurrent requests / file writes
```

Entity metadata is retrieved and files are written in parallel, and entities and custom APIs are processed at the same time. Each concurrent request uses its own clone of the Dataverse connection. Without `--parallel` the degree is the server's `RecommendedDegreesOfParallelism`, limited to 1-8; the banner shows `auto` and the resolved value is logged after connecting.

The generated files are identical for every degree. Dataverse may throttle bursts of requests (service protection limits) - lower the value if you see throttling errors.

## Cancellation

**Ctrl+C** stops the run cleanly: pending work is cancelled, the log file is flushed and the exit code is `130`. Files already written stay on disk.
