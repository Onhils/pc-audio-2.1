# 🐕 Návod: zvuk na novém počítači

Hodný pejsku, tohle zvládneš. Dělej přesně kroky po sobě. Nic nepřeskakuj.

---

## 🔌 Krok 1: Zapoj kabely

Všechno se zapojuje **vzadu do počítače, přímo do základní desky**. Nikdy ne do předního panelu skříně.

| Odkud | Kam |
|---|---|
| 🟢 **zelený** jack v PC | **Penta → INPUT FRONT** (dva cinche, levý a pravý) |
| 🟠 **oranžový** jack v PC: **červený** cinch | **Penta → vstup SUBWOOFER** |
| 🟠 **oranžový** jack v PC: **bílý** cinch | **Penta → vstup CENTRE** (je prázdný, jen ať se nepovaluje) |
| **Penta → SUBWOOFER OUT** | **Y kabel** → oba cinch vstupy na subu |
| **Penta → SPEAKER OUT FRONT** | sloupy Mythos Four (červená na červenou, černá na černou) |
| **Penta → CENTER SPEAKER OUT** | centr Mythos Three (jen v režimu 3.1 a 5.1, viz níž) |
| ⚫ **černý** jack v PC | **Penta → INPUT REAR** (jen v režimu 5.1) |
| **Penta → SPEAKER OUT REAR** | 2× Mythos Five za postelí (jen v režimu 5.1) |

```
PC zelený ─────────────► Penta INPUT FRONT ──► sloupy
PC oranžový ─ červený ─► Penta SUB in
            └ bílý ────► Penta CENTRE in
                         Penta SUB OUT ──Y──► Velodyne (oba vstupy)
```

## 🎛️ Krok 2: Nastav přepínače

**Na subu Velodyne vzadu:**
- `INTERNAL X-OVER / SUBWOOFER DIRECT` → **SUBWOOFER DIRECT**
- `PHASE` → **180**
- `VOLUME` → zhruba na 3–4 tečky od minima. Doladí se v kroku 5.

**Na Pentě vzadu:**
- `PRE LEVEL FRONT` → **asi 80 %**

## 💻 Krok 3: Jedno tlačítko 🔘

1. Zmáčkni klávesu **Windows** (Super), napiš **Terminál** a zmáčkni **Enter**.
2. Zkopíruj celý tenhle řádek, vlož ho do terminálu (**Ctrl+Shift+V**) a zmáčkni **Enter**:

```bash
sudo dnf install -y git && git clone https://github.com/Onhils/pc-audio-2.1 ~/pc-audio-2.1 && ~/pc-audio-2.1/setup.sh
```

3. **Heslo:** zeptá se na heslo k počítači. Napiš ho a zmáčkni Enter. Při psaní se nic nezobrazuje, to je normální. 🙈
4. Počkej, až se objeví **„6/6 HOTOVO 🎉“**. Všechny řádky mají mít zelenou fajfku ✓.

> Když už složka `~/pc-audio-2.1` existuje (spouštíš to podruhé), stačí:
> ```bash
> cd ~/pc-audio-2.1 && git pull && ./setup.sh
> ```

## 🎬 Režim 2.1 nebo 3.1 (s centrem)?

- **2.1** = jen sloupy + sub. Tohle je výchozí.
- **3.1** = navíc **centr Mythos Three** na dialogy. Postav ho **doprostřed pod plátno**, natoč ho na postel a zapoj ho do **Penta → CENTER SPEAKER OUT**.

Přepnutí (kdykoliv, oběma směry):

```bash
cd ~/pc-audio-2.1 && ./setup.sh 3.1     # zapnout centr
cd ~/pc-audio-2.1 && ./setup.sh 2.1     # zpátky bez centru
```

Ve 3.1 jdou v **mpv** během filmu přepínat dialogy: **F1** = z centru, **F2** = ze sloupů (jako 2.1), **F3** = mix. Hodí se na srovnání ve stejné scéně.

📱 **Z telefonu:** aplikace **KDE Connect** (spárovaná s PC přes GSConnect) → tvůj počítač → **Spustit příkaz**. Najdeš tam: Dialogy CENTR / SLOUPY / MIX, **Poslech: POSTEL / STŮL** (basy vyladěné pro místo, odkud posloucháš; pamatuje se i po restartu), **220 Hz: UBRAT / PŮVODNÍ** (porovnání „nafouklosti“ hlasů, funguje i mimo mpv), Zpět 5 s, Pauza, **Smyčka** (1× začátek, 2× konec → úsek se pořád opakuje, 3× zrušit). `setup.sh` to nastaví sám, když je telefon spárovaný.

Po přepnutí na 3.1 jednou spusť `./kalibrace.sh`, vyber **5) Hlasitost CENTRU** a točením **PRE LEVEL CENTRE** vzadu na Pentě srovnej centr se sloupy.

## 🔈 Režim 5.1 (zadní Mythos Five) – připraveno, zatím nevyzkoušeno naživo

1. **Nejdřív provizorně:** postav Mythos Five za hlavu postele, co nejvýš (50–100 cm nad uši), natoč je přes postel dopředu, ne přímo do uší.
2. Zapoj **černý jack** z PC → **Penta INPUT REAR**, reproduktory → **Penta SPEAKER OUT REAR**.
3. Změř metrem: **hlava → sloup** a **hlava → zadní reproduktor** (v metrech). Zpoždění = (sloup − zadní) ÷ 0,343 → milisekundy. Příklad: 3,8 m a 0,9 m → (3,8 − 0,9) ÷ 0,343 ≈ **8 ms**.
4. Spusť (8 nahraď svým číslem):
   ```bash
   cd ~/pc-audio-2.1 && REAR_DELAY_MS=8 ./setup.sh 5.1
   ```
5. `./kalibrace.sh` → **6) Hlasitost ZADNÍCH**: točíš **PRE LEVEL REAR** na Pentě, dokud zadní neukazují stejně dB jako sloupy.
6. Na telefonu je **Zadní: ZAP / VYP** – vypnuté zadní se přimíchají do sloupů. Ideální na porovnání ve stejné scéně (se smyčkou).
7. Nelíbí se? `./setup.sh 3.1` a je to zpátky.

## 🔊 Krok 4: Zkontroluj

- Hlasitost v PC (vpravo nahoře) dej na **100 %** a už na ni nesahej.
- **Hlasitost ovládej jen ovladačem od Penty.** 📺
- Pusť si písničku s basy. **Sub musí hrát.**
- Když jsou zapnuté, zavři a znovu spusť prohlížeč a přehrávač mpv.

## 📍 Sub a sloupy nechej na místě

Ekvalizér je vyladěný přesně na současné místo subu, sloupů, postele a stolu. Proto:

- **Sub:** nehýbat a neotáčet. Už 10–20 cm změní basy pod 100 Hz o několik dB.
- **Sloupy:** pár cm nevadí. Neposouvej je o víc než 10 cm od stěny a neměň natočení.
- **Postel, stůl, velký nábytek, velký koberec:** taky mění basy.
- **Označ si místa:** kousky pásky na podlaze u rohů subu a obou sloupů, k tomu fotka shora. Po úklidu všechno vrať přesně na pásky.

**Když se něco posune a nejde to vrátit:**
1. Půjč si Evin Focusrite Solo + mikrofon CM25. Gain nech, jak ho má Eva (asi 11:30), a zapni **48V**. Air nech vypnutý.
2. Mikrofon dej na střed postele do výšky uší, mluvicí stranou k reproduktorům.
3. Požádej Clauda o měření (`scripts/mereni-mikrofonem.py`, 2 minuty). Ukáže, jestli ekvalizér pořád sedí, a když ne, upraví ho.
4. Nakonec Evě vrať Solo jako dřív: **48V vypnout, Air zapnout**.

Bez mikrofonu jde použít telefon (Krok 5), je ale mnohem méně přesný.

## 🎯 Krok 5: Doladění (jen když je potřeba)

Dělá se, když je nový pokoj, posunutý sub nebo basy prostě nesedí. Potřebuješ telefon s aplikací **Sound Meter**.

```bash
cd ~/pc-audio-2.1 && ./kalibrace.sh
```

V nabídce jdi popořadě:
1. **Hraje sub?** Zahraje jen sub. Když nehraje, zkontroluj kabely z kroku 1.
2. **Hlasitost sub/sloupy:** telefon polož na postel tam, kde máš hlavu. Točíš **knobem na subu**, dokud nebude sub i sloupy ukazovat stejně dB.
3. **Fáze:** zapiš 4 čísla. Nech fázi na té poloze, kde vyšla **vyšší** čísla. Naposledy to bylo 180°.
4. **Měření basů:** zapiš 11 čísel a pošli je Claudovi. Upraví ekvalizér.
5. **Hlasitost centru** (jen 3.1): střídá se levý sloup, centr a pravý sloup. Točíš **PRE LEVEL CENTRE** na Pentě, dokud centr neukazuje stejně dB jako sloupy.

---

## 🆘 Když něco nejde

| Co se děje | Co udělat |
|---|---|
| Na konci skriptu je ✗ a červený text | Zkopíruj celý výpis a pošli ho Claudovi. Nic se nerozbilo. |
| Sub nehraje | Je zapnutý? Svítí na něm modrá LED? Je červený cinch ve vstupu SUB na Pentě? Je na subu **SUBWOOFER DIRECT**? |
| Ze sloupů je v tichu slyšet rušení nebo bzučení | Spusť znovu `./setup.sh`. Pokud to nepomůže, jsou kabely opravdu vzadu v desce? |
| Hraje jen jeden sloup | Zelený jack není zasunutý celý nebo je uvolněný cinch na Pentě. |
| Je to moc potichu | Ovladač Penty nahoru. Hlasitost v PC musí být na 100 %. |
| Ve hlasitých scénách to chrčí | Penta je na maximu výkonu. Stáhni ji, nebo jednou natrvalo hlasitost PC na 80 %. |
| Film nemá zvuk z centru (dialogy) | Přehrávej filmy v **mpv**, ten je nastavený správně. Ve 3.1: je centr zapojený do CENTER SPEAKER OUT? Je bílý cinch v Pentě ve vstupu CENTRE? |
| Centr se mi nelíbí | `./setup.sh 2.1` a je to zpátky jako dřív. |

## 🧠 Co ten skript vlastně dělá (pro zvědavé)

- Najde zvukovou kartu a přepne ji na **2.1**, nebo pro **3.1** na 5.1 profil (zadní kanály zůstanou prázdné).
- Basy pod **~100 Hz** posílá do subu. Ve 2.1 přes PipeWire (`lfe-cutoff = 200`, protože číslo v PipeWire je dvojnásobek skutečného dělení), ve 3.1 vlastním filtrem, který navíc odebere basy z centru a pošle je do subu. Křivka je v obou režimech stejná.
- Zapne **ekvalizér místnosti** (38 Hz −7 dB, 70 Hz −9 dB, 120 Hz −10 dB, ve sloupech +6 dB na 93 Hz; u stolu profil STŮL: 38 Hz −5, 78 Hz −4, 110 Hz −10, 130 Hz −4; měřeno mikrofonem), změřený v pokoji s postelí.
- Vypne **uspávání zvukové karty** a po každém přihlášení ji krátce „probudí“, aby v tichu nebylo slyšet rušení.
- Nastaví **mpv**, aby filmy 5.1 správně smíchal do 2.1 a neořezával zvuk.
- Na konci **potichu ověří**, že do subu jdou basy a výšky ne.
- Staré nastavení předtím zazálohuje do `~/.config/pc-audio-backup-…`.

Podrobnosti a měření jsou v [README.md](README.md).

Hodný pejsek. 🦴
