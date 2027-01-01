# Test Improver memory
- Rule: no VB.NET analyzer tests.
- Commands: ./build.sh (ok 2027-01-01); then export PATH=$PWD/.dotnet:$PATH DOTNET_ROOT=$PWD/.dotnet; dotnet artifacts/bin/<Proj>/Debug/<tfm>/<Proj>.dll --filter "FullyQualifiedName~<Class>"
- Gotchas: class names may differ from file names; check total>0. Full Extensions.UnitTests run killed (137) in agent env.
- 2027-01-01: ran Tasks 1,2,3,7. PR (branch test-assist/crashdump-running-tests) for CrashDump running-tests report. Created Jan 2027 monthly issue.
- Next: Task 4 (check PR), 5, 6.
- Backlog: CrashDumpSequenceFileHandler read-error path; DeploymentUtilityBase, MethodInfoExtensions, TestingPlatformAutoRegisteredExtensions (check existing coverage first).
