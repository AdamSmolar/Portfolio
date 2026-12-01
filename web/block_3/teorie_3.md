# Teorie programování v pythonu

## Co jsem se naučil

```python
PAIN_1 = python
```

 ---
## Slovník pojmů

### Install Python

---

**Python Interpreter**
Program (překladač/interpret), který čte zdrojový kód v Pythonu řádek po řádku a převádí ho na strojový kód, aby ho počítač dokázal vykonat.

---

**IDLE / IDE (Integrated Development Environment)**
Vývojové prostředí (např. VS Code, PyCharm nebo základní IDLE), ve kterém se kód píše, ladí a spouští.

---

**REPL (Read-Eval-Print Loop)**
Interaktivní prostředí Pythonu v příkazovém řádku (shell), které přečte zadaný příkaz, vyhodnotí ho, vypíše výsledek a čeká na další vstup.

---

**PATH (systémová proměnná)**
Nastavení operačního systému, které říká příkazovému řádku, kde má hledat spustitelné soubory (např. `python`), aby je bylo možné spustit z jakékoliv složky.

---

**pip (Python Package Installer)**
Správce balíčků pro Python, který slouží k instalaci a správě externích knihoven a modulů třetích stran.

---

### Loops and Sequences

---

**Sequence (Sekvence)**
Uspořádaná kolekce prvků, ke kterým lze přistupovat pomocí jejich pozice (indexu). Mezi základní sekvence v Pythonu patří řetězce (`str`), seznamy (`list`) a n-tice (`tuple`).

---

**List (Seznam)**
Měnitelná (mutable) uspořádaná kolekce prvků zapsaná v hranatých závorkách `[]`. Může obsahovat různé datové typy a lze do ní prvky přidávat, odebírat nebo je měnit.

---

**Tuple (N-tice)**
Neměnitelná (immutable) uspořádaná kolekce prvků zapsaná v kulatých závorkách `()`. Po jejím vytvoření nelze prvky měnit, přidávat ani odebírat.

---

**Index (Indexování)**
Číselná pozice prvku v sekvenci. V Pythonu se indexuje od `0` (první prvek má index `0`, poslední prvek má záporný index `-1`).

---

**Slicing (Řezání)**
Technika pro získání podsekvence (výřezu) ze seznamu, n-tice nebo řetězce pomocí zápisu `[start:stop:step]`.

---

**For Loop (Cyklus for)**
Řídicí struktura, která postupně projde (iteruje) všechny prvky v zadané sekvenci nebo iterovatelném objektu a pro každý z nich vykoná blok kódu.

---

**While Loop (Cyklus while)**
Řídicí struktura, která opakovaně vykonává blok kódu tak dlouho, dokud je zadaná logická podmínka vyhodnocena jako pravdivá (`True`).

---

**range()**
Vestavěná funkce, která generuje posloupnost celých čísel. Často se používá v kombinaci s cyklem `for` pro opakování akce určitý počet krát.

---

**enumerate()**
Vestavěná funkce, která při procházení sekvence vrací zároveň index prvku i samotnou hodnotu prvku.

---

**zip()**
Vestavěná funkce, která spojí dvě nebo více sekvencí do jedné a umožní je procházet paralelně po dvojicích (nebo n-ticích).

---

**List Comprehension (Generátorová notace seznamu)**
Zkrácený a čitelný způsob vytvoření nového seznamu na jednom řádku pomocí cyklu `for` a volitelné podmínky `if` uvnitř hranatých závorek.

---

**break / continue**
Příkazy pro řízení běhu cyklu. `break` okamžitě ukončí celý cyklus, zatímco `continue` přeskočí zbytek aktuální iterace a přejde na další krok cyklu.

---

### Dictionaries and Sets

---

**Dictionary / dict (Slovník)**
Měnitelná kolekce dat uložená ve složených závorkách `{}`, která ukládá hodnoty ve formátu párů **klíč: hodnota** (`key: value`). Klíče musí být unikátní a neměnitelné.

---

**Key-Value Pair (Pár klíč–hodnota)**
Základní stavební prvek slovníku, kde unikátní identifikátor (klíč) odkazuje na konkrétní uložená data (hodnotu).

---

**.get() (Metoda slovníku)**
Bezpečný způsob získání hodnoty ze slovníku podle klíče. Pokud klíč neexistuje, nevyvolá chybu, ale vrátí `None` (nebo zadanou výchozí hodnotu).

---

**.keys() / .values() / .items()**
Metody slovníku pro přístup k jeho obsahu: `.keys()` vrací pohled na všechny klíče, `.values()` na všechny hodnoty a `.items()` na dvojice `(klíč, hodnota)`.

---

**Set (Množina)**
Neuspořádaná kolekce **unikátních** prvků zapsaná ve složených závorkách `{}` (prázdná množina se vytváří funkcí `set()`). Automaticky odstraňuje duplicity a nepodporuje indexování.

---

**Set Operations (Množinové operace)**
Matematické operace nad množinami, jako jsou sjednocení (`|` / `.union()`), průnik (`&` / `.intersection()`), rozdíl (`-` / `.difference()`) a symetrický rozdíl (`^`).

---

**Hashable (Hašovatelný objekt)**
Objekt, jehož hodnota se během jeho životnosti nemění (je immutable, např. `int`, `str`, `tuple`). Pouze hašovatelné objekty mohou být klíčem ve slovníku nebo prvkem množiny.

---

**Module (Modul)**
Soubor s příponou `.py` obsahující definice funkcí, proměnných a tříd, který lze pomocí příkazu `import` znovu použít v jiných programech.

---

**Standard Library (Standardní knihovna)**
Sada vestavěných modulů, které jsou součástí každé instalace Pythonu (např. `math`, `random`, `datetime`) a není nutné je doinstalovávat.

---

### Error Handling

---

**Syntax Error (Syntaktická chyba)**
Chyba v zápisu kódu, která porušuje pravidla jazyka Python (např. chybějící dvojtečka nebo špatné odsazení). Program se kvůli ní vůbec nespustí.

---

**Exception (Výjimka)**
Chyba, která nastane až během běhu programu (runtime), přestože je syntaxe správně (např. dělení nulou `ZeroDivisionError` nebo přístup k neexistujícímu klíči `KeyError`).

---

**try / except**
Blok kódu pro ošetření výjimek. Kód, který může vyvolat chybu, se umístí do bloku `try`, a pokud chyba nastane, vykoná se záchranný kód v bloku `except` místo pádu programu.

---

**else (v ošetření výjimek)**
Volitelný blok za `except`, který se provede pouze tehdy, pokud v bloku `try` nenastala žádná výjimka.

---

**finally**
Volitelný blok na konci `try/except` konstrukce, který se vykoná **vždy** – bez ohledu na to, zda výjimka nastala, nebo ne (používá se např. pro zavření souborů nebo uvolnění zdrojů).

---

**raise**
Klíčové slovo, kterým programátor záměrně vyvolá (vyhodí) konkrétní výjimku, pokud dojde k nežádoucímu stavu v logice programu.

---

**Traceback (Výpis trasování chyby)**
Chybové hlášení v konzoli, které ukazuje přesnou cestu volání funkcí, číslo řádku a typ výjimky, kde program selhal.

---

**Debugging (Ladění)**
Proces hledání, analýzy a odstraňování chyb (bugů) v programu, například pomocí výpisů (`print()`), debuggeru v IDE nebo krokování kódu.

---

## [Praktická část](/prakt_3.md)
## [Zdroje](/zdroje_3.md)


