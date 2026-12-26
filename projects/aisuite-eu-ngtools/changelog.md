# Changelog of @aisuite-eu/ngtools
Typescript modules and services of AI Suite used by the rest of the application:
- Timedelay directive : trigger an event and return object in new state
- LinSce module, provides access to labeling in the World Desk Reference database for AI Suite

Newest version first. Each release has a `## <version>` heading, the release workflow reads it (release notes, version check).

## 3.1.1 - 26/12/2026
Maintenance release, the code of the library is the same as in 3.0.1 (3.1.0 was not published).
- built and tested with Angular 22.3.4, peerDependencies unchanged (Angular `>=21 <23`, rxjs `^7.4.0`)
- development packages updated to their latest version, TypeScript stays at 6.0 as required by Angular 22
- demo application can be built as a single JavaScript file (`npm run publish`)

## 3.0.1 - 29/09/2026
First version published on npm, it includes the changes of 3.0.0 below.
- `LanguageService.switchLingua(lingua, uiLanguageJS)` changes the operation language at run time (labels of the previous language are dropped)
- `linsceLocalisation` pipe takes the language as optional 3rd argument, to be re-evaluated when the language changes
- demo application (`projects/demo`) shows all the components, `ng lint` (angular-eslint) covers the library
- `ais-linsce-display` (`AisuiteNgtoolsComponent`) stays public, its styles moved to `aisuite-ngtools.component.less`, the tags no longer show the indentation of the template
- licence stated as GPL-3.0-only (SPDX) in `package.json` and README, as the licence text of the readme always said, copyright 2021-2026

## 3.0.0 - 24/09/2026
First version prepared for npm as `@aisuite-eu/ngtools`, BREAKING CHANGES for consumers.
- package renamed `aisuite-ngtools` => `@aisuite-eu/ngtools` (project folder is `projects/aisuite-eu-ngtools`)
- component selectors prefix `lib-` => `ais-` (`ais-currency-input`, `ais-limitslider`, ...) and directive `[libModalHost]` => `[aisModalHost]`
- `provideAisuiteTstools` => `provideAisuiteNgtools`, `AisuiteTstoolsComponent` => `AisuiteNgtoolsComponent`
- `LocalisePipe` => `LinScePipe`, template pipe `localise` => `linsceLocalisation`
- `LinSceConfig` and `LinSceConfigService` are exported (typing of the config, override of the token in tests)
- `LanguageService` no longer modifies the config object given by the application, nor logs to the console at start
- lint clean, tests with coverage (`npm run test:lib`), rxjs declared as peer dependency, `CommonModule` dropped for `NgClass`/`NgStyle`
- `aisuite-ngtools.module.ts` renamed `provide-aisuite-ngtools.ts`, new type `LinSceExportFormula` for `uiLanguageJS`
- new optional config : `routes` (server routes, `LinSceRoutes`, `DEFAULT_LINSCE_ROUTES`) and `docHeaderTemplate` (default : AISuite signature)
- peerDependencies loosened to Angular `>=21 <23` (only tested on Angular 22)
- `LICENSE.txt` added to the package, `package.json` metadata completed (homepage, bugs, keywords, public access)

## Before 3.0.0
- 08/03/2021 : concentrated into AISuiteModule (aisuite.module.ts  and ged.module.ts)
- 10/08/2021 : linsce call to repo using API ; require Angular module call API on same url root, variable is set in Environment, NO CROSS SITE SCRIPTING ALLOWED
- 11/10/2022 : make it into package for npm => aisuite-ngtools, how to : https://www.geekstrick.com/lesson/generate-an-angular-library/
- 03/11/2022 : integrate Form reactive components
- 21/03/2023 : angular v15 breaking change on this.fb.group...
- 20/10/2023 : angular v16
- 18/10/2024 : test angular v18
- 24/01/2025 : new deploy
- 28/03/2025 : form reactive validation on compressed id
- 16/04/2025 : form reactive validation on empty compressed id
- 01/11/2025 : test angular v19
- 04/11/2025 : test angular v20
- 02/07/2026 : test angular v21
- 02/09/2026 : test angular v22 (start using Claude Code)
- 09/09/2026 : update all package to latest
- 21/09/2026 : add unit testing to library
