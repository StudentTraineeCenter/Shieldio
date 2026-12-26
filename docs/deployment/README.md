# Nasazení vlastní kopie

Pro prohlížení stránek v počítači stačí [lokální HTTP server](../../README.md#lokální-spuštění-a-první-úprava). Vlastní veřejné nasazení vyžaduje nastavení domén, Workerů a služeb pro nový repozitář.

## Co nastavit před zveřejněním

1. Připrav vlastní Cloudflare účet, doménu a jména Workerů. Přepiš produkční adresy a názvy ve Wrangler konfiguracích i v `.github/workflows/`.
2. Uprav [směrování Webu a Code](../../assets/js/platform-routes.mjs) a projdi kanonické adresy, sitemapu a odkazy na sdílené projekty.
3. Před publikací zkontroluj kontaktní formulář na [úvodu](../../index.html), formulář na [stránce RED](../../products/RED.html) a [externí školní dotazník](../../company/dotaznik.html). Pro vlastní nasazení použij vlastní formuláře nebo je vypni.
4. Projdi konfiguraci GitHub Actions před zapnutím nasazování. Pro svoje Workery, testovací prostředí a úložiště použij vlastní přístupové údaje a vazby.

## Konfigurace Workers

| Část | Konfigurace | Worker / vstup | Assets | Custom Domain v konfiguraci |
|---|---|---|---|---|
| Hlavní web | [wrangler.jsonc](../../wrangler.jsonc) | `shieldio-web`, `workers/main-web.mjs` | `.`, binding `ASSETS`, Worker první | Doména se nastavuje v Cloudflare účtu |
| Programovací editor | [wrangler.code.jsonc](../../wrangler.code.jsonc) | `shieldio-code`, `workers/code-web.mjs` | Sestavený editor a jeho assety | V konfiguraci je oficiální doména Shieldio |
| Testovací editor | [wrangler.code-stage.jsonc](../../wrangler.code-stage.jsonc) | `shieldio-code-stage`, `workers/code-stage.mjs` | Sestavený editor a jeho assety | V konfiguraci je oficiální testovací doména Shieldio |

## OAuth pro agenty (zatím není aktivní)

Příprava pro autentizované MCP rozhraní přes Cloudflare Access Managed OAuth je v [návodu k OAuth](oauth-access.md). Veřejný web a `/mcp` zůstávají anonymní; OAuth discovery začne být funkční až po vytvoření Access aplikace, nastavení AUD a team domény. Nikdy se nepublikují fiktivní autorizační/tokenové endpointy.

## Workflow převzatá z oficiálního repozitáře

| Workflow | Automatické spuštění | Ruční spuštění / výsledek |
|---|---|---|
| [deploy-main-worker.yml](../../.github/workflows/deploy-main-worker.yml) | Relevantní Web změny na `main` | Bezpečnost + Web testy → hlavní Web → živé ověření |
| [test-web.yml](../../.github/workflows/test-web.yml) | Relevantní Web PR; také voláno z Web deploymentu | Úplná sada Web testů bez nasazení |
| [deploy-platform-apps.yml](../../.github/workflows/deploy-platform-apps.yml) | Relevantní Code změny na `main`, `release/**` a PR | Bezpečnost + Code testy → na release větvi CodeStage, na main ověřené produkční vydání Code |
| [test-arduino.yml](../../.github/workflows/test-arduino.yml) | Voláno z Code pipeline | `workflow_dispatch`; úplné funkční, browser a AVR testy bez nasazení |
| [deploy-code-stage.yml](../../.github/workflows/deploy-code-stage.yml) | Voláno Code pipeline po kontrolách interní release větve | Izolovaný CodeStage a skutečný živý test |
| [deploy-code-release.yml](../../.github/workflows/deploy-code-release.yml) | Voláno Code pipeline na main po kontrolách | Pouze stejný strom jako ověřený CodeStage kandidát → Code → živé ověření |

Při úpravě spouštěčů aktualizuj tuto tabulku. Filtry Code cest udržuj v `deploy-platform-apps.yml`; vlastní testy v `test-arduino.yml`. Praktický postup popisuje [vývoj a vydávání Web/Code](../development/release-isolation.md).

Cloudflare workflow potřebují secret `CLOUDFLARE_API_TOKEN`.

## Custom Domain a kontrola po nasazení

Cloudflare pro Worker Custom Domain spravuje DNS záznam i HTTPS certifikát; ruční CNAME cíl nezadávej. Pokud na zvoleném hostu existuje A, AAAA nebo CNAME, nejprve ověř jeho účel a před připojením vyřeš konflikt. Záznam patřící jiné službě nemaž bez zajištění přechodu.

Doménu lze připojit také v **Workers & Pages → příslušný Worker → Settings → Domains & Routes → Add → Custom Domain**.

Po nasazení ověř HTTPS a očekávaný stav na odpovídající doméně.

[Zpět na README](../../README.md) · [Mapa repozitáře](../development/repository-map.md)
