---
id: decision-1
title: >-
  Egy felismerő verify workflow; minden repóspecifikus rész a repó dev:verify
  céljában
date: '2026-12-06T02:02:29Z'
status: accepted
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
A `verify` GitHub Actions workflow 2026-12-06-án 32 személyes repóban repónként másolt fájl volt, a SonarQube workflow 27-ben. A másolatok eltértek egymástól (trigger, időkorlát, pinek, külön telepítő- és lint-lépések), központilag nem lehetett őket módosítani, a karbantartásuk ügynökmunkát és a github-managerben külön kényszerítő szabályokat igényelt.

A felmérés szerint a 32 `verify.yml` közül 19 a `task dev:verify`, 7 a `task verify` célt hívta; 8-ban nem volt más lépés, 18-ban voltak a kapun kívüli, repóspecifikus lépések (függőségtelepítés, külön lint vagy build, image-építés, rendszercsomagok, Android SDK).

Irányelv: convention over configuration. A cél, hogy minden repó ugyanazt a megoldást használja, és a workflow-k egy helyen legyenek fejleszthetők.

A döntés napja: 2026-12-06. Források: a 32 `verify.yml` felmérése; a github-manager `repo_ruleset` és `self_hosted_runners` szabályai. Kapcsolódó feladatok: TASK-1, TASK-2, TASK-3 ebben a repóban; a github-manager TASK-53, TASK-54, TASK-55, TASK-56 feladata.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Egyetlen közös `verify` reusable workflow van, ebben a nyilvános repóban. Minden repó szó szerint azonos hívó fájlt kap (`.github/workflows/verify.yml`), amelyet a github-manager szállít és tart azonosan; a hívó a mozgó `v1` címkére hivatkozik.

A közös workflow a hívó repó fájljaiból ismeri fel az eszközláncot (`.python-version` vagy `uv.lock`, `.nvmrc`, `pnpm-lock.yaml`, `.java-version`, `gradlew`, `go.mod`, `AndroidManifest.xml`), a runnert a repó láthatóságából vezeti le, és a repó `task dev:verify` célját futtatja. Minden repóspecifikus lépés a repó `dev:verify` céljába tartozik. A workflow-nak nincs repónkénti kapcsolója vagy beállítása.

A `v1` címke automatikusan lép előre, amikor a `main` ágon az önteszt (mintaprojektek) zöld. A három mátrixos repó (`dodu`, `maven-mcp`, `video-converter-cluster`) kivétel: megtartja a saját workflow-ját, és egyetlen központi listán szerepel a github-managerben.

Hatókör: a `verify`, majd második lépésben a SonarQube workflow. A `deploy` és a `release` workflow-k közösítése későbbre marad.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- Egy változtatás egy helyen történik, és a következő futástól minden repóra érvényes; a hívót a Renovate nem módosítja.
- A közös workflow egyetlen hibapont: egy hibás változat minden repó kapuját megállítja. Ezt az önteszt és a `v1` címke visszamozgatása kezeli.
- A repó `main` ága és a `v1` címke a privát repók self-hosted runnerein futó kód forrása. A `main` csak pull requesttel módosítható, a workflow titkot nem használ, az actionök commit-azonosítóra vannak rögzítve.
- A kötelező check neve a hívó repókban `verify / verify`; a github-manager ezt külön kezeli, az átállás idejére is.
- A 18 repóban, ahol a kapun kívül is vannak lépések, azokat a `dev:verify`-ba kell költöztetni, repónként egy feladattal.
- A runner képének kell tartalmaznia azt, amit a workflow nem telepít (Docker, rendszercsomagok); ami hiányzik, azt a `dev:verify` telepíti.
- A `docs/` kezdetű ágak pull requestjei ellenőrzés nélkül olvaszthatók be.
- A Maven- és a Rust-eszközlánc, valamint a mátrixos futtatás nincs támogatva; aki ezt igényli, kivétel-repó marad.
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- Nyelvenkénti reusable workflow-k (Python, Node.js, Gradle, Go külön): elvetve, mert a hívónak választania kellene közülük, ami repónkénti beállítás; a vegyes eszközláncú repók nem férnek bele, és a hívó nem lehetne azonos minden repóban.
- Composite action, amelyet a repó saját workflow-jának jobja hív: elvetve, mert a repónkénti workflow-fájl megmaradna (trigger, runner, időkorlát, concurrency), tovább sodródna, és a check neve miatti előny nem ér ennyit. Ez a változat a github-manager akkori kötelezőcheck-szabályához igazodott volna; az irány az volt, hogy a github-manager igazodjon a jó megoldáshoz.
- A repónkénti másolatok megtartása, a `verify-workflow` skill karbantartásával: elvetve, mert minden változás 32 pull request, és a skillbe írt pineket semmi nem frissíti.
- Bemenetekkel paraméterezett közös workflow (eszközlánc, verzió, extra lépések bemenetként): elvetve, mert a beállítás visszakerülne a hívókba, és a hívók eltérnének.
<!-- SECTION:ALTERNATIVES:END -->

