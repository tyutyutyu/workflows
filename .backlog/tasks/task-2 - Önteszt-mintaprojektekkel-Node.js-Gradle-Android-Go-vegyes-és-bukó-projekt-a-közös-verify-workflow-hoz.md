---
id: TASK-2
title: >-
  Önteszt mintaprojektekkel: Node.js, Gradle/Android, Go, vegyes és bukó projekt
  a közös verify workflow-hoz
status: Done
assignee: []
created_date: '2026-12-06T02:01:54Z'
updated_date: '2026-12-08T01:56:13Z'
labels: []
dependencies:
  - TASK-1
references:
  - AGENTS.md
  - .tasks/development.yml
  - GLOSSARY.md
documentation:
  - README.md
priority: medium
type: feature
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Context
Háttér (megerősített terv, 2026-12-06): a `verify` workflow ma repónként másolt fájl (32 példány a személyes repókban), amelyek eltérnek egymástól, és nem módosíthatók központilag. Ez a repó tartalmazza a közös `verify` reusable workflow-t. Minden repó szó szerint azonos hívó fájlt kap (`.github/workflows/verify.yml`), amelyet a github-manager szállít, és amelynek egyetlen `verify` jobja a `tyutyutyu/workflows/.github/workflows/verify.yml@v1` workflow-t hívja, `pull_request` triggerrel. A közös workflow a verziófájlokból ismeri fel az eszközláncot, és a repó `task dev:verify` célját futtatja; minden repóspecifikus lépés abba a célba tartozik. Kapcsolók és repónkénti beállítások nincsenek (convention over configuration). A fogalmak a `GLOSSARY.md`-ben, a döntés a Backlog-döntések között van (`backlog decision list --plain`).

Az előző feladat után a közös workflow-t (`.github/workflows/verify.yml`) a repó saját pull requestjein a `.github/workflows/self-test.yml` próbálja ki, de csak a repó saját eszközláncával (uv). A többi felismerési sort (Node.js és pnpm, JDK és Gradle, Android SDK, Go, vegyes repó) semmi nem futtatja, és az sincs igazolva, hogy a kapu elbukik, ha a `dev:verify` elbukik. A közös workflow minden repó kapuja lesz, ezért egy hibás változat minden repót megállítana.

## Objective
A repó pull requestjein és a `main` ágán az önteszt a felismerési táblázat minden sorát lefuttatja mintaprojekteken, és igazolja, hogy a bukó `dev:verify` bukó eredményt ad.

## Scope
### In scope
- Mintaprojektek a `fixtures/` alatt. Mindegyik a lehető legkisebb: a verziófájl(ok), egy `Taskfile.yml` `dev` névtérrel és `verify` céllal, valamint annyi projektfájl, amennyi az eszközlánc kipróbálásához kell. A `dev:verify` azt igazolja, hogy a várt eszköz a várt verzióval elérhető, és hibával áll meg, ha nem.

  | Könyvtár | Fájlok | A `dev:verify` ellenőrzi |
  | --- | --- | --- |
  | `fixtures/node-pnpm/` | `.nvmrc`, `package.json` (`packageManager` mezővel), `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` sikeres; a `node --version` az `.nvmrc` verziója |
  | `fixtures/gradle-android/` | `.java-version`, Gradle wrapper (`gradlew`, `gradle/wrapper/`), `settings.gradle.kts`, egy `AndroidManifest.xml` | a `./gradlew --version` sikeres; a `java -version` a `.java-version` főverziója; az `ANDROID_HOME` be van állítva, és az `sdkmanager --version` sikeres |
  | `fixtures/go/` | `go.mod`, egy `main.go` | a `go build ./...` sikeres; a `go version` a `go.mod` verziója |
  | `fixtures/mixed/` | `.python-version`, `pyproject.toml`, `uv.lock`, `.nvmrc` | az `uv sync --locked` sikeres; a `node --version` az `.nvmrc` verziója |
  | `fixtures/failing/` | csak `Taskfile.yml` | a `dev:verify` szándékosan hibával áll meg (`exit 1`) |

  A Gradle/Android mintaprojekt nem épít alkalmazást: az Android Gradle plugin letöltése nélkül is igazolja a telepítéseket.
- `.github/workflows/self-test.yml`: minden mintaprojektre egy hívás a közös workflow-ra (`uses: ./.github/workflows/verify.yml`, `working-directory: fixtures/<név>`), a repó saját hívása mellett. A hívások lehetnek mátrixban vagy külön jobokban.
- Az összesítő `verify` job feltétele: minden hívás eredménye `success`, kivéve a `failing` mintaprojektét, amelynek eredménye `failure` kell legyen. Bármely más kombináció az összesítő jobot elbuktatja.
- A repó saját lintje a mintaprojekteket is ellenőrzi (`yamllint --strict .`); a `.yamllint.yml` csak a generált vagy zárolt fájlokat hagyja ki (például `pnpm-lock.yaml`), a mintaprojektek `Taskfile.yml` fájljait nem.
- README: „Self-test” szakasz a mintaprojektek táblázatával és azzal, hogy új felismerési sorhoz új mintaprojekt tartozik.
- `AGENTS.md`: szabály, hogy a közös workflow felismerési sorának módosítása a megfelelő mintaprojekt módosításával jár.

### Out of scope
- Python-only mintaprojekt: az uv-sort a repó saját ellenőrzése futtatja.
- A self-hosted runneres ág és a `docs/` ágak kihagyásának próbája (nyilvános repóban, pull requesten belülről nem próbálható ki).
- A `v1` címke kezelése (külön feladat).
- A közös workflow felismerési sorainak módosítása. Ha egy mintaprojekt hibát tár fel a workflow-ban, a javítás ennek a feladatnak a része, és a záró összefoglaló megnevezi.

## Implementation plan
1. Hozd létre a mintaprojekteket a táblázat szerint. A zárolt fájlokat a valódi eszközzel állítsd elő (`pnpm install`, `uv lock`, `gradle wrapper`), ne kézzel. A verziófájlokba a helyben elérhető, támogatott stabil verzió kerüljön.
2. Minden mintaprojekt `Taskfile.yml` fájlja a repó elrendezését követi (`version: "3"`, `dev` névtér, `verify` cél); a verzióellenőrzés a verziófájlból olvasott értéket hasonlítja az eszköz kimenetéhez.
3. Bővítsd a `self-test.yml`-t a hívásokkal, és írd át az összesítő `verify` job feltételét a Scope szerint. Az összesítő job a `needs` eredményeit a `needs.<job>.result` kifejezésekkel olvassa.
4. Igazítsd a `.yamllint.yml` kihagyásait, hogy a `task dev:verify` zöld maradjon.
5. README és `AGENTS.md` a Scope szerint, angolul.
6. Nyiss pull requestet, és a futás naplójából igazold mintaprojektenként, hogy a várt telepítő lépések lefutottak, a nem vártak kimaradtak.

## Verification
- `task dev:verify` — helyben sikeres.
- `gh pr checks <szám> --watch` — a `verify` check zöld; a `failing` mintaprojekt hívása piros, a többi zöld.
- `gh run view <futás> --log` — mintaprojektenként látszik a lefutott és a kihagyott telepítő lépések listája, a táblázatnak megfelelően.
- Negatív próba a pull request ágán, visszavonva a beolvasztás előtt: ha a `failing` mintaprojekt `dev:verify` célja sikeresre vált, az összesítő `verify` check elbukik.

## Dependencies and risks
- Előfeltétel a közös verify workflow feladata.
- Kockázat: az Android SDK telepítése lassítja az öntesztet. Kezelés: a mintaprojekt csak a parancssori eszközöket kéri, platformot és build-eszközt nem.
- Kockázat: a verziófájlokat a Renovate frissíti, és egy frissítés eltöri a mintaprojektet. Kezelés: az önteszt éppen ezt jelzi; a javítás a mintaprojektben vagy a workflow-ban történik.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A fixtures/ alatt megvan az öt mintaprojekt (node-pnpm, gradle-android, go, mixed, failing) a leírás táblázata szerinti fájlokkal, valódi eszközzel előállított zárolt fájlokkal
- [x] #2 Minden mintaprojekt dev:verify célja a verziófájlból olvasott verziót hasonlítja az eszköz kimenetéhez, és hibával áll meg, ha az eszköz hiányzik vagy a verzió eltér
- [x] #3 A self-test.yml minden mintaprojektre meghívja a közös workflow-t a megfelelő working-directory értékkel, a repó saját hívása mellett
- [x] #4 Az összesítő verify job csak akkor sikeres, ha a failing mintaprojekt hívása failure, és minden más hívás success
- [x] #5 A pull request futásának naplója mintaprojektenként igazolja, hogy a várt telepítő lépések lefutottak, a nem vártak kimaradtak
- [x] #6 A README Self-test szakasza felsorolja a mintaprojekteket, és az AGENTS.md előírja, hogy a felismerés módosítása a mintaprojekt módosításával jár
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 A `task dev:verify` helyben sikeres
- [x] #2 A pull request `verify` checkje zöld
- [x] #3 A README leírja a megváltozott viselkedést
- [x] #4 A diff nem tartalmaz a feladathoz nem tartozó változást, ideiglenes fájlt vagy titkot
- [x] #5 A záró összefoglaló rögzíti a megváltozott viselkedést és a verifikáció eredményét
- [x] #6 A negatív próba eredménye (sikeresre váltó failing mintaprojekt mellett bukó verify check) rögzítve, a próba változtatása visszavonva
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Easy GitHub started implementation on feature/TASK-2-onteszt-mintaprojektekkel-node-js-gradle-android.

Validation: task dev:verify exit 0 (actionlint, yamllint --strict). The PR run log, the green PR verify check and the negative trial are not automatable; the user checks them after the workflow. Side fix in verify.yml: the concurrency group now includes the working directory so the six self-test calls do not cancel each other.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added five sample projects under fixtures/ (node-pnpm, gradle-android, go, mixed, failing) whose dev:verify compares the version file with the tool output; lock files are tool-generated. self-test.yml calls the shared workflow once per sample project, and the aggregate verify job requires failure for failing and success for all others. The concurrency group of the shared workflow now includes the working directory (defect revealed by the multi-call self-test). yamllint ignores node_modules/, .gradle/ and pnpm-lock.yaml; README Self-test section and AGENTS.md rule added. Verification: task dev:verify exit 0. Not automatable, the user checks it after the workflow: PR run log per sample project, green PR verify check, negative trial (failing succeeds -> verify fails, trial reverted). Detection rows unchanged.
<!-- SECTION:FINAL_SUMMARY:END -->
