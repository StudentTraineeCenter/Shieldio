
🇨🇿 Čeština | [🇬🇧 English](README.en.md)

# Shieldio

Tento repozitář obsahuje výukový web Shieldio, projekty a návody k desce RED a programovací editor. Stránky jsou dostupné v češtině a angličtině.

Jako referenci k projektu lze využít oficiální web Shieldio, produkční editor a původní repozitář.

## Obsah repozitáře

| Část | Popis |
|---|---|
| Web | Úvodní stránka, první kroky, přehled desek a podklady pro učitele. |
| Návody a projekty | Návody k desce RED od zapojení po první program, včetně ukázkových programů. |
| Programovací editor | Režim Basic pro RED a režim Pro s podporou Arduino C++, desek Uno/Nano, knihoven a sériových nástrojů. |
| Sdílené soubory | Styly, skripty, fotografie a překlady ve složce `assets/`. |
| Testy a dokumentace | Podklady pro lokální vývoj, testování, orientaci v repozitáři a nasazení. |

## Lokální spuštění

Hlavní web tvoří statické HTML, CSS a JavaScript.

V kořenové složce repozitáře spusť:

```bash
python3 -m http.server 3000
```

Web bude dostupný na adrese http://localhost:3000.

Sdílení projektů a některé další funkce vyžadují spuštění Cloudflare Workeru.

## Vývoj a testování

Při úpravách obsahu zkontroluj český text v HTML a obě jazykové verze v překladech.

Kontrolu stránek, odkazů a překladů spustíš příkazem:

```bash
python3 tests/site-content.test.py
```

Přímé nahrávání programů na desku vyžaduje podporu Web Serial v desktopovém prohlížeči Chrome nebo Edge.

## Vlastní nasazení

Pro vlastní nasazení nastav vlastní účet a doménu. Zkontroluj formuláře, konfiguraci služeb a odkazy na oficiální služby Shieldio.

Další informace najdeš v dokumentaci repozitáře.

## O projektu

Shieldio je modulární vzdělávací STEM platforma, která školám pomáhá s výukou elektrotechniky a programování prostřednictvím intuitivního hardwaru a softwaru.

Autor: Adam Hlásný
