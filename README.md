# Shieldio Web pro předání

Tato větev obsahuje výukový web Shieldio, projekty a návody k desce RED a programovací editor. Stránky jsou v češtině a angličtině. Jako referenci k projektu můžeš použít [oficiální web Shieldio](https://shieldio.cz/), [produkční editor](https://code.shieldio.cz/instructions/blokovy-editor) a [původní repozitář](https://github.com/Shieldio/Shieldio-web).

## Co je v této větvi

| Část | Co obsahuje a kde začít |
| --- | --- |
| Web | [Úvodní stránka](index.html), postup [Jak začít](start/), [přehled desek](products/) a [podklady pro učitele](pro-ucitele/). |
| Návody a projekty | [Přehled projektů](projekty/) a [návody k RED](instructions/baseline/red/) vedou od zapojení k prvnímu programu. K některým úlohám patří [ukázkové programy](assets/code/). |
| Programovací editor | [Zdroj stránky editoru](instructions/blokovy-editor.html) a moduly v `assets/js/`. Jednoduchý režim je určený pro RED. Pokročilý režim přidává Arduino C++, klasické Uno/Nano, knihovny a sériové nástroje. Podrobnosti jsou v [dokumentaci editoru](docs/editor/README.md). |
| Sdílené soubory | [Přehled složky `assets`](assets/README.md) ukazuje, kde jsou styly, skripty, fotografie a [slovník překladů](assets/data/i18n.json). |
| Testy a dokumentace | [Příručka pro přispěvatele](docs/development/contributing.md) popisuje lokální vývoj a testy. [Dokumentace](docs/README.md) obsahuje mapu souborů a podklady k nasazení. |

## Lokální spuštění a první úprava

Hlavní web tvoří statické HTML, CSS a JavaScript. Spusť tento příkaz z kořene repozitáře.

```bash
python3 -m http.server 3000
```

Na [localhostu](http://127.0.0.1:3000/) si projdi úvodní stránku, [první kroky s deskou](http://127.0.0.1:3000/start/) a [místní editor](http://127.0.0.1:3000/instructions/blokovy-editor.html). Přes HTTP se načtou i překlady. Sdílení projektů a další funkce Cloudflare Workeru vyžadují jeho spuštění.

Při úpravě textu zkontroluj český text v HTML a oba jazyky v [překladech](assets/data/i18n.json). Kontrolu stránek, odkazů a překladů spustíš příkazem `python3 tests/site-content.test.py`. Přímé nahrávání programu na desku vyžaduje Web Serial v desktopovém Chrome nebo Edge.

## Vlastní nasazení

Pro vlastní zveřejnění nastav vlastní účet a doménu, prověř formuláře a odkazy na oficiální služby Shieldio. Podrobný postup je v [příručce k nasazení](docs/deployment/README.md).

[Mapa repozitáře](docs/development/repository-map.md) · [Pokyny pro úpravy](AGENTS.md) · [Knihovna ShieldioDisplay](https://github.com/Shieldio/ShieldioDisplay)
