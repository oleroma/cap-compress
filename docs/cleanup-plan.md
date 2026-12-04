# Code cleanup plan

Bring cap-compress up to the shared code rules: AGENTS.md step 2 (read `.agents/docs/style.md` before
writing code, every bug fix adds a test, scratch files go in `build/`) and complexity limits in the
full checks. One feature branch per step. Refactors only: behaviour doesn't change, and the tests
pass before and after. Show Olex each step's plan before starting it, and tick steps off here as they merge.

## Where it stands (audit of main, 2026-12-04)
- Stray files: none. Nothing built or scratch is committed.
- Small codebase: 1,637 lines of C# in 3 files, 342 lines of tests.
- Complexity: no function over cyclomatic complexity (CCN) 25. Closest: `Engine.MakePlan`
  (80 lines, CCN 23) and `Prefs.Load` in `MainForm.cs` (CCN 23). Two functions over 100 lines, both
  in tests (`UiTest.Script` 119 lines).
- Style: about 28 lines with bare numbers, 4 ifs nested 6+ levels, 3 `Count == 0`-style checks.
- Tests: `EngineTest` runs in quick-test. `UiTest` is only compiled in full-check, never run.
  No bug-fix commits since October, so nothing is missing a test yet.
- Nothing was run: the build and tests need Windows (Framework `csc`). Run them on the PC first.

## Plan
1. **Baseline.** Run quick-test and full-check on the PC on main and note the result, so later
   steps can show nothing broke. Run `UiTest.exe` once by hand too, and say whether it passes.
2. **Complexity check in full-check** (a hook change: Olex tests it himself). The .NET Framework
   `csc.exe` can't load the analyzers that give CA1502/CA1505, so this repo needs another tool.
   Show Olex the options before adding one (for example a short script around the free `lizard`
   tool, if Python is on the PC, failing above CCN 25 and 100 lines). Ask, don't pick.
3. **Split `Engine.MakePlan` and `Prefs.Load`** into named steps. Add `EngineTest` cases first
   for the paths `MakePlan` takes that no test covers.
4. **Style pass** on the files touched in step 3: named constants for bare numbers (sizes, bitrates,
   pixel sizes), early returns for the deep ifs. Don't churn code you aren't otherwise touching.
5. **Run `UiTest`** somewhere (full-check or quick-test), if step 1 shows it passes reliably. Ask Olex first.
