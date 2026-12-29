# RobocopyWCX — fork backlog

Upstream: https://github.com/chuikoff/RobocopyWCX. Original MIT license, copyright notices and attribution must be retained. `main` remains untouched; work takes place on `development` or feature branches, with reviewed PRs before integration.

**Status: paused.** Resume only after the language-switching utility is debugged and the owner explicitly resumes this project. No implementation or releases yet.

## Safety audit backlog

Preliminary static review findings and hypotheses; reproduce on Windows before treating runtime behavior as confirmed.

- Cancellation/retry: test partial destination files, timestamp behavior, `/XC /XN /XO` and `/Z` interaction; never report incomplete files as verified.
- `engine.cpp`: distinguish copied, skipped, verified, failed and canceled; verify destination rather than source existence; handle Robocopy exit-code bit flags including mismatches (4–7).
- `select.cpp`: detect flattened-name collisions before copying, including Ctrl+B selections.
- Resolve path aliases, SUBST, junctions, mount points and network aliases; reject unsafe source/destination overlap.
- Test concurrent WCX jobs and callback ownership; serialize jobs if necessary; preserve Robocopy internal parallelism.
- Review temporary `.rbc` ownership before cleanup, Job Object failure behavior, INI save failures and build.ps1 wildcard archive deletion.
- Preserve BadOption, `/XJ`, QuoteArg and SplitFileList protections; run existing tests plus regression tests.

## Later, only after safety fixes

Optional checksum verification, metadata preservation, portable configuration/logs, explicit cache/flush semantics and sensible thread profiles. Keep system Robocopy as the copy engine. No Explorer hooks or registry integration. No destructive moves or automatic overwrite in initial test scope. Test only with disposable data until reviewed.
