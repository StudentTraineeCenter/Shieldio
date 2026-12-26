# Sdílené soubory

[Přehled projektu](../README.md) · [Dokumentace](../docs/README.md)

| Složka | Obsah |
| --- | --- |
| [css/](css/) | Sdílený `style.css`, úvodní stránka `home.css` a styly editoru `arduino-programming.css`. |
| [js/](js/) | Ovládání webu, překlady, návody a programovací editor. |
| [data/](data/) | Slovník překladů `i18n.json`, vyhledávací index a verze Webu a Code. |
| [images/](images/) | Fotografie RED, montážní kroky a ilustrační podklady. |
| [icons/](icons/) | Loga a ikony podle [pravidel značky](../docs/development/brand.md). |
| [code/](code/) | Ukázkové programy pro projekty. |
| [arduino/](arduino/) | Podklady a přibalená knihovna pro webový kompilátor. |

## Editor

- `js/blockly-editor.js` a `js/shieldio-blocks.js`: pracovní plocha a generování programu.
- `js/arduino-programming.mjs`: ovládání editoru a návaznost kompilace na nahrávání.
- `js/arduino-source-editor.mjs` a `js/arduino-diagnostics.mjs`: úpravy C++ a vysvětlení chyb.
- `js/arduino-compiler-worker.mjs` a `js/avr-compiler.mjs`: překlad programu.
- `js/arduino-flasher.mjs`: přenos do desky přes USB.

Architekturu, omezení a testy popisuje [dokumentace editoru](../docs/editor/README.md).
