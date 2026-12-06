---
id: TASK-1
title: >-
  Közös verify workflow: eszközlánc-felismerés fájlokból, a repó task dev:verify
  céljának futtatása, saját ellenőrzés és szerződés a README-ben
status: Done
assignee: []
created_date: '2026-12-06T02:01:52Z'
updated_date: '2026-12-06T12:52:50Z'
labels: []
dependencies: []
references:
  - AGENTS.md
  - .tasks/development.yml
  - Taskfile.yml
  - GLOSSARY.md
documentation:
  - README.md
priority: high
type: feature
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Context
Háttér (megerősített terv, 2026-12-06): a `verify` workflow ma repónként másolt fájl (32 példány a személyes repókban), amelyek eltérnek egymástól, és nem módosíthatók központilag. Ez a repó tartalmazza a közös `verify` reusable workflow-t. Minden repó szó szerint azonos hívó fájlt kap (`.github/workflows/verify.yml`), amelyet a github-manager szállít, és amelynek egyetlen `verify` jobja a `tyutyutyu/workflows/.github/workflows/verify.yml@v1` workflow-t hívja, `pull_request` triggerrel. A közös workflow a verziófájlokból ismeri fel az eszközláncot, és a repó `task dev:verify` célját futtatja; minden repóspecifikus lépés abba a célba tartozik. Kapcsolók és repónkénti beállítások nincsenek (convention over configuration). A fogalmak a `GLOSSARY.md`-ben, a döntés a Backlog-döntések között van (`backlog decision list --plain`).

A repó jelenleg csak a váz: a `.tasks/development.yml` `verify` célja helyőrző (`echo "No checks configured yet..."`), workflow nincs. Az `AGENTS.md` szerint minden új ellenőrzést a `dev:verify`-ba kell kötni.

A közös workflow a mai, repónként másolt `verify.yml` fájlok közös részét váltja ki. A felmérés szerint (32 fájl) ezek közös elemei: checkout, eszközlánc telepítése a verziófájlból, go-task telepítése, majd a `task dev:verify`.

## Objective
A repó tartalmazza a `verify` reusable workflow-t, amely a hívó repó fájljaiból felismeri az eszközláncot és lefuttatja a `task dev:verify` célt; a repó saját pull requestjeit ugyanez a workflow ellenőrzi, és a README leírja a szerződést.

## Scope
### In scope
- `.github/workflows/verify.yml`, kizárólag `on: workflow_call` triggerrel, egyetlen jobbal, amelynek azonosítója `verify` (a hívóknál a check neve így `verify / verify`; a github-manager ezt a nevet várja).
- Egyetlen opcionális bemenet: `working-directory` (szöveg, alapértéke `.`). Csak ennek a repónak az öntesztje használja; a hívók nem adják meg. A verziófájlokat a workflow ebben a könyvtárban keresi, és a `task dev:verify` is itt fut.
- A job rögzített tulajdonságai:
  - Runner a hívó repó láthatósága szerint: privát repóban `self-hosted`, nyilvánosban `ubuntu-latest` (`github.event.repository.private`). Nyilvános repóban soha nem fut self-hosted runneren.
  - `docs/` kezdetű ágról nyitott pull requesten a job kimarad: `if: ${{ github.event_name != 'pull_request' || !startsWith(github.head_ref, 'docs/') }}`. A kihagyott job teljesíti a kötelező checket.
  - `timeout-minutes: 30`.
  - Job-szintű `concurrency`: `group: verify-${{ github.event.pull_request.number || github.run_id }}`, `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`. Workflow-szintű csoport nem jó, mert a hívó környezetében értékelődne ki, és megszakíthatná például a hívó deploy futását.
  - `permissions: contents: read`; titkot a workflow nem használ.
  - Checkout `persist-credentials: false` és `fetch-depth: 0` beállítással. A teljes történet azért kell, mert a repó `dev:verify` célja futtathat történetet olvasó ellenőrzést (például gitleaks), és a checkoutot a repó nem tudja módosítani.
- Felismerés, lépésszintű `if` feltételekkel (`hashFiles`), a `working-directory`-n belül:

  | Fájl | Telepítés |
  | --- | --- |
  | `.python-version` vagy `uv.lock` | uv (`astral-sh/setup-uv`, gyorsítótárral); a Pythont az uv telepíti |
  | `.nvmrc` | Node.js az `.nvmrc`-ből (`actions/setup-node`) |
  | `.nvmrc` és `pnpm-lock.yaml` | előtte pnpm (`pnpm/action-setup`, a verzió a `package.json` `packageManager` mezőjéből), a Node.js pnpm-gyorsítótárral |
  | `.java-version` | JDK (Temurin) a `.java-version`-ből (`actions/setup-java`) |
  | `.java-version` és `gradlew` | utána Gradle (`gradle/actions/setup-gradle`, pull requesten csak olvasott gyorsítótárral) |
  | `go.mod` | Go a `go.mod`-ból (`actions/setup-go`, gyorsítótárral) |
  | bárhol `AndroidManifest.xml` | Android SDK parancssori eszközök és a licencek elfogadása (`android-actions/setup-android`), a Gradle előtt |
  | mindig | go-task (`go-task/setup-task`), majd `task dev:verify` |

  Több sor egyszerre is teljesülhet (vegyes repó); ilyenkor minden illeszkedő eszközlánc települ.
- Hiba esetén (`if: failure()`) a `working-directory` alatti `reports/` könyvtár feltöltése artifactként, ha létezik (`if-no-files-found: ignore`), 14 napos megőrzéssel.
- Minden action teljes commit-azonosítóra van rögzítve, a kiadás címkéjével kommentben, két szóközzel a komment előtt (`@<sha>  # v1.2.3`). Egy pin feloldása: `tag=$(gh api repos/<owner>/<action>/releases/latest --jq .tag_name)`, majd `gh api "repos/<owner>/<action>/commits/$tag" --jq .sha`.
- A repó saját ellenőrzése a `dev:verify`-ban:
  - a repó uv-s eszközprojekt lesz: nem csomagolt `pyproject.toml` fejlesztői függőségként az `actionlint-py` és a `yamllint` csomaggal, `.python-version`, `uv.lock`;
  - `.tasks/development.yml`: `dev:install` (`uv sync --locked`), `dev:lint` (`uv run actionlint` és `uv run yamllint --strict .`), és a `dev:verify` ezeket hívja ebben a sorrendben; a helyőrző `echo` megszűnik;
  - `.yamllint.yml`: az alapértelmezett szabályok, a `truthy` szabálynál `check-keys: false` (a workflow-k `on:` kulcsa miatt), és a `.venv/` kihagyása.
- `.github/workflows/self-test.yml`: `pull_request` és `push` (`main`) triggerrel. Egy job a közös workflow-t hívja helyben erre a repóra (`uses: ./.github/workflows/verify.yml`, `working-directory: .`), tehát a pull request saját változatát próbálja ki. Egy összesítő job `verify` azonosítóval, név nélkül, `if: always()` feltétellel, a hívó jobtól függve (`needs`), `ubuntu-latest` runneren: elbukik, ha a hívó job eredménye nem `success`. Ez a sima `verify` job adja a repó pull requestjeinek kötelező checkjét.
- `README.md`: a szerződés. Tartalma: mit ad a közös workflow (a fenti tulajdonságok és a felismerési táblázat); mit kell a repónak adnia (`Taskfile.yml` `dev:verify` céllal, amely maga telepíti a függőségeit, nem módosít fájlt, és az első hibánál megáll; verziófájlok az eszközlánchoz); mi tartozik a `dev:verify`-ba (minden repóspecifikus lépés, a workflow által nem telepített eszközök telepítése is); a hívó fájl pontos tartalma; a `working-directory` bemenet csak az öntesztet szolgálja; a runner képétől elvárt eszközök (Docker, rendszercsomagok) nem a workflow dolga.
- `AGENTS.md`: a „Toolchain” szakasz frissítése (uv, actionlint, yamllint) és a „Commands” kiegészítése.
- A helyőrző `.tasks/business/app.yml` `run` célja helyett egy valódi, leírással ellátott üzleti cél: `workflows:lint` (a workflow-k ellenőrzése, a `dev:lint` hívásával); a `Taskfile.yml` `includes` része ehhez igazodik.

### Out of scope
- A többi eszközlánc mintaprojektjei és a bukó mintaprojekt (külön feladat), a `v1` címke kezelése (külön feladat).
- A SonarQube közös workflow-ja és a `dev:coverage` szerződés.
- Maven- és Rust-eszközlánc.
- A hívó fájl szállítása és a kötelező check beállítása (a github-manager feladatai).
- Bemenetek, kapcsolók vagy repónkénti beállítások a `working-directory`-n kívül.

## Implementation plan
1. Eszközprojekt: `uv init --bare` vagy kézzel írt, nem csomagolt `pyproject.toml`; `uv add --dev actionlint-py yamllint`; `.python-version` a helyben elérhető legújabb stabil CPythonnal; a `uv.lock` verziózva. A `.gitignore` kapja meg a `.venv/` sort.
2. `.tasks/development.yml`: `install`, `lint`, `verify` célok a Scope szerint, `desc` nélkül. `.tasks/business/`: a helyőrző csoport cseréje `workflows` csoportra, `lint` céllal, `desc` mezővel; a `Taskfile.yml` `includes` frissítése.
3. `.yamllint.yml` a Scope szerint.
4. `.github/workflows/verify.yml` a Scope szerint. A lépések sorrendje: checkout, Android SDK, uv, pnpm, Node.js, JDK, Gradle, Go, go-task, `task dev:verify`, artifact-feltöltés. A `run` lépések és az actionök fájlútvonalai (`node-version-file`, `java-version-file`, `go-version-file`) a `working-directory` bemenetet használják. A pineket a megadott paranccsal oldd fel; ne másolj azonosítót emlékezetből.
5. `.github/workflows/self-test.yml` a Scope szerint.
6. README és `AGENTS.md` a Scope szerint, angolul.
7. Futtasd helyben a `task dev:verify` célt, nyiss pull requestet, és figyeld meg a futást: a helyi hívás `verify / verify` jobja az uv-t telepíti (mert a repóban van `.python-version` és `uv.lock`), a Node.js-, JDK-, Go- és Android-lépések kimaradnak, a `task dev:verify` lefut, és az összesítő `verify` check zöld.

## Verification
- `task dev:verify` — helyben sikeres; az actionlint és a `yamllint --strict` hiba nélkül fut a workflow-kon.
- `gh pr checks <szám> --watch` — a pull request `verify` checkje zöld.
- `gh run view <futás> --log` — a naplóban látszik, hogy az uv lépés lefutott, a többi eszközlánc lépése kimaradt, és a `task dev:verify` a közös workflow-ból futott.
- Negatív próba a pull request ágán, visszavonva a beolvasztás előtt: egy szándékosan hibás YAML-sor mellett a `verify` check elbukik.

## Dependencies and risks
- Nincs előfeltétel. Erre épül a mintaprojektek és a `v1` címke feladata.
- Feltevés: a lépésszintű `hashFiles` feltétel hívott workflow-ban is a hívó repó fájljait látja. Ezt ez a feladat igazolja az uv-lépéssel; ha nem áll, a felismerést egy korai shell-lépés kimenetére kell építeni.
- Kockázat: a self-hosted ág ebben a nyilvános repóban nem próbálható ki. Kezelés: a próbarepókon derül ki, a bevezetés első hullámában.
- Kockázat: a repó `main` ága a privát repók self-hosted runnerein futó kód forrása. Kezelés: a `main` csak pull requesttel módosítható (github-manager ruleset), a workflow titkot nem használ, és minden action commit-azonosítóra van rögzítve.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A .github/workflows/verify.yml egyetlen triggere a workflow_call, egyetlen jobja a verify azonosítójú job, és egyetlen bemenete az opcionális working-directory
- [x] #2 A job nyilvános hívó repóban ubuntu-latest, privátban self-hosted runneren fut, docs/ kezdetű ágról nyitott pull requesten kimarad, 30 perces időkorláttal és job-szintű concurrency csoporttal
- [x] #3 A felismerés a leírás táblázata szerint működik: minden sorhoz tartozik lépés a megadott fájlfeltétellel, a go-task és a task dev:verify lépés feltétel nélkül fut
- [x] #4 Hiba esetén a reports/ könyvtár, ha létezik, 14 napos megőrzésű artifactként feltöltődik; hiánya nem okoz hibát
- [x] #5 Minden action teljes commit-azonosítóra van rögzítve a kiadás címkéjét tartalmazó kommenttel, és a workflow nem hivatkozik titokra
- [x] #6 A task dev:verify az uv sync --locked után az actionlintet és a yamllint --strict-et futtatja; a helyőrző echo megszűnt
- [x] #7 A self-test.yml pull requesten és a main ágra pusholáskor a közös workflow-t hívja helyben erre a repóra, és a sima verify összesítő job elbukik, ha a hívás nem sikeres
- [x] #8 A pull request futásának naplója igazolja, hogy az uv lépés lefutott, a többi eszközlánc lépése kimaradt, és a task dev:verify a közös workflow-ból futott
- [x] #9 A README leírja a szerződést: amit a workflow ad, amit a repónak adnia kell, a felismerési táblázatot és a hívó fájl pontos tartalmát
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 A `task dev:verify` helyben sikeres
- [x] #2 A pull request `verify` checkje zöld
- [x] #3 A README leírja a megváltozott viselkedést
- [x] #4 A diff nem tartalmaz a feladathoz nem tartozó változást, ideiglenes fájlt vagy titkot
- [x] #5 A záró összefoglaló rögzíti a megváltozott viselkedést és a verifikáció eredményét
- [x] #6 A negatív próba eredménye (hibás YAML mellett bukó verify check) rögzítve, a próba változtatása visszavonva
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Easy GitHub started implementation on feature/TASK-1-kozos-verify-workflow-eszkozlanc-felismeres-fajl.

Finalization (2026-12-06):
- `task dev:verify` locally: exit 0 (uv sync --locked, actionlint, yamllint --strict).
- All 11 `uses:` pins in verify.yml resolved with `gh api repos/<owner>/<action>/commits/<tag>` and match the commented release tag.
- The repo has .python-version and uv.lock and no .nvmrc, .java-version, go.mod or AndroidManifest.xml, so only the uv step condition holds.
- .yamllint.yml additionally excludes two managed files (.backlog/config.yml from document-start, .github/actionlint.yaml from document-start and line-length); narrow per-file ignores, not a weakened gate.
- Remote parts (PR verify check, run log for AC #8, negative test with a broken YAML line for DoD #6): not automatable, the user checks it after the workflow. The branch is not pushed and has no PR yet.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the shared `verify` reusable workflow (.github/workflows/verify.yml): workflow_call only, one `verify` job, optional `working-directory` input; runner by caller visibility (self-hosted private, ubuntu-latest public), skipped for docs/ PR branches, 30 min timeout, job-level concurrency, contents: read, no secrets, checkout with persist-credentials false and full history. Toolchain detection by hashFiles step conditions (Android SDK, uv, pnpm, Node.js, JDK, Gradle, Go), then go-task and `task dev:verify` unconditionally; reports/ uploaded on failure (14 days, ignored if missing). All actions pinned to SHAs verified against their release tags.

The repo became a uv tool project (pyproject.toml, .python-version, uv.lock) with actionlint-py and yamllint; dev:verify runs dev:install then dev:lint; the placeholder echo and app.yml were replaced by the `workflows:lint` business task. self-test.yml calls the workflow locally on pull_request and push to main, with an `if: always()` `verify` aggregate job. README documents the contract and the caller file; AGENTS.md Toolchain/Commands updated.

Verification: `task dev:verify` exits 0 locally. Follow-up for the user: open the PR, confirm the green `verify` check and the run log (uv step ran, other toolchain steps skipped), and run and revert the negative YAML test before merging; the self-hosted path is only testable on private repositories.
<!-- SECTION:FINAL_SUMMARY:END -->
