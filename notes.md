# Test Improver memory
- Rule: no VB.NET analyzer tests.
- Commands: ./build.sh (ok 2027-01-01); then export PATH=$PWD/.dotnet:$PATH DOTNET_ROOT=$PWD/.dotnet; dotnet artifacts/bin/<Proj>/Debug/<tfm>/<Proj>.dll --filter "FullyQualifiedName~<Class>"
- Gotchas: class names may differ from file names; check total>0. Full Extensions.UnitTests run killed (137) in agent env.
- Repo has issues DISABLED (has_issues=false): skip Task 7 and Task 5; no monthly issue exists.
- Incremental build can leave some TFMs stale after edits during a build; touch the file and check test totals per TFM.
- 2027-01-01: Tasks 1,2,3. PR #4 (CrashDump running-tests report), open draft, clean on 2027-01-02.
- 2027-01-02: Tasks 3,4,5. PR (branch test-assist/crashdump-sequence-read-error).
- Next: Task 6, 2, 4.
- Backlog: TestingPlatformAutoRegisteredExtensions (check coverage first). DeploymentUtility, MethodInfoExtensions already have tests.
