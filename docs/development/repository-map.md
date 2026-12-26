# Mapa repozitáře

Přehled souborů ve větvi pro předání. Nastavení samostatné kopie popisuje [příručka k nasazení](../deployment/README.md).

| Část | Vstup a hlavní soubory | Konfigurace nasazení |
|---|---|---|
| Hlavní web | [`index.html`](../../index.html), [první kroky](../../start/), [desky](../../products/), [podklady pro učitele](../../pro-ucitele/) a [společné soubory](../../assets/README.md). | [`wrangler.jsonc`](../../wrangler.jsonc) |
| Projekty RED | [Přehled projektů](../../projekty/), [návody k RED](../../instructions/baseline/red/), [skript interaktivních průvodců](../../assets/js/guide-engine.js) a [ukázkové programy](../../assets/code/). | Hlavní web |
| Programovací editor | [Stránka editoru](../../instructions/blokovy-editor.html), [`blockly-editor.js`](../../assets/js/blockly-editor.js), [definice bloků](../../assets/js/shieldio-blocks.js) a moduly `assets/js/arduino-*.mjs`. | [Code](../../wrangler.code.jsonc) a [CodeStage](../../wrangler.code-stage.jsonc) |

## Sdílené soubory

- `assets/data/i18n.json` a `assets/js/lang.js`: překlady hlavního webu za běhu; český fallback v HTML odpovídá slovníku.
- `assets/css/style.css`, další styly a `assets/js/`: vzhled, navigace, editor a společné ovládání.
- [`tests/`](../../tests/): testy obsahu, vyhledávání, průchodů návody a editoru.
- `.github/workflows/`: automatické a bezpečnostní testy a nasazení Workers; přesné rozdělení popisuje [Nasazení](../deployment/README.md).
- `docs/`: technické podklady a kontroly; `AGENTS.md` v kořeni a `docs/development/brand.md` obsahují pravidla úprav.

[Zpět na README](../../README.md) · [Jak přispívat](contributing.md)
