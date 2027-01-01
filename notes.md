# Perf Improver memory
- 2026-10-25: first run. Commands copied from instructions (build.sh, -test, -pack), unvalidated. Backlog empty. Tasks run: 1 (partial), 7.
- 2026-10-26: run 2; created monthly issue (none found). No perf work done.
- 2026-10-27: run 3; monthly issue still not found via search; no perf work. Backlog still empty.
- 2026-11-01: run 4; monthly issue still not found via search; created Nov issue. No perf work.
- 2026-11-02: run 5; monthly issue still not found via search (likely created run 4, index lag); skipped creating to avoid duplicate. No perf work.
- 2026-12-01: run 6; searches found no monthly issue; created Dec issue. No perf work.
- 2026-12-03: run 7; search again finds no monthly issue (index lag likely); no action taken to avoid duplicate. No perf work.
- 2026-12-04: run 8; no action taken (monthly issue search unreliable). No perf work.
- 2027-01-01: run 9 (tasks 2,3). ROOT CAUSE: repo has_issues=false, so skip Task 7/5 unless enabled; don't create issues. PR opened: TreeNodeFilter span matching (branch perf-assist/treenodefilter-span).

## Validated commands
- ./restore.sh (~1 min), then ./.dotnet/dotnet build <proj> -c Release
- Tests: ./.dotnet/dotnet artifacts/bin/<Proj>/Release/<tfm>/<Proj>.dll [--filter "FullyQualifiedName~X"]
- Microbench: test/Performance/MSTest.Performance.Benchmarks (BDN), or a scratch app in /tmp/gh-aw/agent referencing before/after DLLs (dirs must not be nested in the scratch project; verify md5)

## Backlog
- Check other per-node paths (server-mode serialization, terminal reporter). TreeNodeFilter property filters unmeasured.
