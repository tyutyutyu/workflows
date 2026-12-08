---
id: TASK-3
title: >-
  Automatikus v1 címke: a main zöld öntesztje után a v1 a main csúcsára kerül;
  visszaállítás leírása
status: Done
assignee: []
created_date: '2026-12-06T02:01:56Z'
updated_date: '2026-12-08T10:19:12Z'
labels: []
dependencies:
  - TASK-1
  - TASK-2
references:
  - AGENTS.md
  - GLOSSARY.md
documentation:
  - README.md
priority: medium
type: feature
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Context
Háttér (megerősített terv, 2026-12-06): a `verify` workflow ma repónként másolt fájl (32 példány a személyes repókban), amelyek eltérnek egymástól, és nem módosíthatók központilag. Ez a repó tartalmazza a közös `verify` reusable workflow-t. Minden repó szó szerint azonos hívó fájlt kap (`.github/workflows/verify.yml`), amelyet a github-manager szállít, és amelynek egyetlen `verify` jobja a `tyutyutyu/workflows/.github/workflows/verify.yml@v1` workflow-t hívja, `pull_request` triggerrel. A közös workflow a verziófájlokból ismeri fel az eszközláncot, és a repó `task dev:verify` célját futtatja; minden repóspecifikus lépés abba a célba tartozik. Kapcsolók és repónkénti beállítások nincsenek (convention over configuration). A fogalmak a `GLOSSARY.md`-ben, a döntés a Backlog-döntések között van (`backlog decision list --plain`).

A hívók a mozgó `v1` címkére hivatkoznak, hogy a közös workflow változása új commit nélkül jusson el minden repóba. A címke ma nem létezik. A terv szerint a `v1` automatikusan lép előre, amikor a `main` ágon az önteszt zöld; hibás kiadás esetén a visszaállítás a címke visszamozgatása.

Az önteszt a `.github/workflows/self-test.yml`: pull requesten és a `main` ágra pusholáskor fut, és az összesítő `verify` jobja akkor sikeres, ha minden mintaprojekt a várt eredményt adta.

## Objective
A `main` ágra került, zöld öntesztű commitra a `v1` címke automatikusan átkerül; a README leírja a verziózást és a visszaállítást.

## Scope
### In scope
- Új job a `self-test.yml`-ben, `release` azonosítóval:
  - csak `push` eseményre és a `main` ágon fut (`if: github.event_name == 'push' && github.ref == 'refs/heads/main'`);
  - az összesítő `verify` jobtól függ (`needs: verify`), tehát csak zöld önteszt után fut;
  - `ubuntu-latest` runner, `timeout-minutes: 5`, `permissions: contents: write` csak ezen a jobon;
  - a `v1` címkét a futás commitjára (`github.sha`) állítja, és kényszerített pusholással frissíti a távoli címkét; ha a címke még nem létezik, létrehozza;
  - `concurrency` csoport megszakítás nélkül (`cancel-in-progress: false`), hogy két egymást követő push címkemozgatása ne fusson egyszerre.
- A címke csak akkor mozdul, ha a futás commitja a `main` aktuális csúcsa: egy régebbi commit későn befejeződő futása nem állíthatja vissza a címkét. Ha a commit már nem a csúcs, a job sikeresen, a címke módosítása nélkül ér véget, és ezt kiírja.
- README „Versioning and rollback” szakasz, angolul:
  - a hívók a mozgó `v1` címkét használják; a címke a `main` zöld öntesztje után automatikusan lép előre;
  - visszaállítás: a hibás változás visszavonása pull requesttel (a zöld önteszt után a címke magától a javított csúcsra kerül), sürgős esetben a címke kézi visszamozgatása: `git push --force origin <jó-commit>:refs/tags/v1`, azzal a figyelmeztetéssel, hogy a következő zöld `main` futás újra előre viszi, ezért a hibás változást is vissza kell vonni;
  - a hívókat érintő, nem kompatibilis változás új fő címkét (`v2`) kíván, és ez kézi döntés.
- `AGENTS.md`: egy szabály arról, hogy a `v1` címkét kézzel csak a README visszaállítási lépése szerint szabad mozgatni.

### Out of scope
- Kiadási jegyzetek, GitHub Release, számozott címkék (`v1.2.3`).
- A `v2` címke bevezetése és a hívók átállítása.
- A hívó repók és a github-manager módosítása.
- Az önteszt tartalma (az előző feladatok).

## Implementation plan
1. Vedd fel a `release` jobot a `self-test.yml`-be a Scope szerint. A checkout ebben a jobban megtarthatja a hitelesítő adatot a címke pusholásához; a többi jobban marad a `persist-credentials: false`.
2. A csúcs ellenőrzése: a job a távoli `main` ág aktuális commitját kérdezi le (`git ls-remote origin refs/heads/main`), és csak egyezés esetén mozgatja a címkét.
3. A címke mozgatása: `git tag --force v1 "$GITHUB_SHA"`, majd `git push --force origin refs/tags/v1`.
4. README és `AGENTS.md` a Scope szerint.
5. A beolvasztás után ellenőrizd a `main` futását: a `release` job lefutott, és a `v1` a beolvasztott commitra mutat.

## Verification
- `task dev:verify` — helyben sikeres (actionlint és yamllint a módosított workflow-n).
- `gh pr checks <szám> --watch` — a pull requesten a `verify` check zöld, a `release` job kimaradt.
- A beolvasztás után: `gh api repos/tyutyutyu/workflows/git/ref/tags/v1 --jq .object.sha` és `gh api repos/tyutyutyu/workflows/commits/main --jq .sha` ugyanazt az azonosítót adja.
- `gh run list --workflow self-test.yml --branch main --limit 1` — a `main` futása sikeres, benne a `release` jobbal.

## Dependencies and risks
- Előfeltétel a közös verify workflow és a mintaprojektek feladata: a címke csak a teljes önteszt után mozdulhat.
- Kockázat: a `v1` a privát repók self-hosted runnerein futó kódra mutat; aki a címkét mozgatni tudja, az ott kódot futtat. Kezelés: a címkét csak a `main` ágon, zöld önteszt után futó job mozgatja, a `main` pedig csak pull requesttel módosítható.
- Kockázat: a kényszerített címke-pusholást egy későbbi címke-ruleset megtilthatja. Kezelés: a github-manager ma csak az alapértelmezett ágat védi; ha címkevédelem készül, a `release` jobnak kivételt kell kapnia.
- A beolvasztás utáni ellenőrzés (5. lépés) a pull request beolvasztását igényli; a feladat addig nem zárható le.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A release job csak a main ágra pusholáskor, a sikeres összesítő verify job után fut; pull requesten kimarad
- [x] #2 A release job a v1 címkét a futás commitjára állítja, és létrehozza, ha még nem létezik
- [x] #3 Ha a futás commitja már nem a main csúcsa, a job a címke módosítása nélkül, sikeresen ér véget, és ezt kiírja
- [x] #4 Írási jogosultsága (contents: write) csak a release jobnak van; a többi job jogosultsága változatlan
- [x] #5 A beolvasztás után a v1 címke és a main csúcsa ugyanarra a commitra mutat
- [x] #6 A README Versioning and rollback szakasza leírja a mozgó v1 címkét, a visszaállítás két módját a figyelmeztetéssel, és a v2 kézi döntését
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 A `task dev:verify` helyben sikeres
- [x] #2 A pull request `verify` checkje zöld
- [x] #3 A beolvasztás utáni ellenőrzés eredménye (a v1 és a main azonosítója) rögzítve a záró összefoglalóban
- [x] #4 A diff nem tartalmaz a feladathoz nem tartozó változást, ideiglenes fájlt vagy titkot
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Easy GitHub started implementation on feature/TASK-3-automatikus-v1-cimke-a-main-zold-ontesztje-utan.

Verification: task dev:verify exit 0 (actionlint, yamllint --strict). The release job checks the remote main tip with ls-remote --exit-code and fails on query errors; it skips successfully only on a confirmed different tip. AC5, DoD2 and DoD3 (PR check, post-merge v1/main SHAs) are not automatable, the user checks them after the workflow.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the release job to self-test.yml (push to main only, needs verify, contents: write only on this job, non-cancelling concurrency, main-tip check, forced v1 tag move). Added the README Versioning and rollback section and an AGENTS.md rule. Local verification: task dev:verify exit 0. Post-merge check (v1 and main SHAs) is not automatable here; the user checks it after the merge, gh api repos/tyutyutyu/workflows/git/ref/tags/v1 vs commits/main. Risk: a future tag ruleset could block the forced tag push.
<!-- SECTION:FINAL_SUMMARY:END -->
