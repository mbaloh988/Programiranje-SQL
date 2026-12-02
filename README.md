<!--
author: Miha Baloh
email: 
language: sl
comment: Interaktivni delovni zvezek za učenje osnovnih SQL ukazov (SELECT, ALIAS, DISTINCT, WHERE, operatorji) v 2. letniku.
-->

# Osnove poizvedb v jeziku SQL

V tem delovnem zvezku se boš naučil pridobivati in filtrirati podatke iz podatkovnih tabel z uporabo osnovnih ukazov jezika SQL. Spoznal boš, kako izbereš točno določene stolpce, jih začasno preimenuješ ter odstraniš podvojene vrednosti. Poleg tega boš vadil postavljanje pogojev z različnimi operatorji in nadomestnimi znaki, da najdeš le želene zapise.

## Razlaga

* **SELECT** pridobi podatke iz izbranih stolpcev (ali vseh stolpcev z `*`) iz podatkovne tabele in jih vrne v začasni tabeli rezultatov.
* **AS (SQL ALIAS)** začasno preimenuje stolpec ali tabelo za boljšo berljivost rezultata, pri čemer osnovna tabela ostane nespremenjena.
* **DISTINCT** poskrbi, da se v rezultatu (ali pri štetju s funkcijo `COUNT`) prikažejo samo neponavljajoče se, unikatne vrednosti stolpca.
* **WHERE** filtrira zapise in prikaže samo tiste, ki izpolnjujejo navedeni pogoj (uporablja se tudi pri ukazih `UPDATE` in `DELETE`).
* **Aritmetični operatorji** (`+`, `-`, `*`, `/`, `%`) omogočajo izvajanje osnovnih matematičnih računov neposredno v poizvedbah.
* **LIKE** in nadomestna znaka **%** (nič, en ali več znakov) ter **_** (natanko en znak) iščeta določene besedilne vzorce znotraj stolpca.
* **BETWEEN** izbere vrednosti znotraj danega vključujočega obsega (številke, besedilo ali datumi), kjer sta vključeni začetna in končna vrednost.
* **IN** omogoča navajanje več dovoljenih vrednosti v pogoju `WHERE` in nadomesti več zaporednih operatorjev `OR`.
* **AND**, **OR** in **NOT** združujejo ali zanikajo pogoje v stavku `WHERE` (pri `AND` morajo veljati vsi pogoji, pri `OR` vsaj eden, `NOT` pa vrne zapise, kjer pogoj ne velja).

| Ukaz / Operator | Namen uporabe | Primer sintakse |
| :--- | :--- | :--- |
| `SELECT` | Izbira stolpcev iz tabele | `SELECT stolpec1, stolpec2 FROM ime_tabele;` |
| `AS` (Alias) | Začasno preimenovanje stolpca ali tabele | `SELECT država AS 'Ime države' FROM države;` |
| `DISTINCT` | Prikaz unikatnih (neponavljajočih) vrednosti | `SELECT DISTINCT regija FROM države;` |
| `WHERE` | Filtriranje zapisov glede na pogoj | `SELECT država FROM države WHERE prebivalstvo >= 1000000;` |
| `+`, `-`, `*`, `/`, `%` | Aritmetično računanje v poizvedbi | `SELECT država, prebivalstvo / površina FROM države;` |
| `LIKE` (`%`, `_`) | Iskanje besedilnih vzorcev | `SELECT * FROM Customers WHERE City LIKE 'ber%';` |
| `BETWEEN` | Izbira vrednosti znotraj vključujočega obsega | `SELECT * FROM izdelek WHERE cena BETWEEN 3 AND 6;` |
| `IN` | Preverjanje ujemanja z več vrednostmi hkrati | `SELECT * FROM stranke WHERE država IN ('Nemčija', 'Francija');` |
| `AND`, `OR`, `NOT` | Združevanje in zanikanje pogojev | `SELECT * FROM stranka WHERE država = 'Nemčija' AND mesto = 'Berlin';` |

## Preveri svoje znanje

Katero ključno besedo uporabimo, če želimo v rezultatu preprečiti podvajanje vrednosti v stolpcu?

[( )] `ALIAS`
[(X)] `DISTINCT`
[( )] `BETWEEN`
[( )] `LIKE`

Kateri znak v operatorju `LIKE` nadomešča natanko en poljuben znak (na primer pri vzorcu `'_ondon'`)?

[( )] `%`
[( )] `*`
[(X)] `_`
[( )] `?`

Katere vrednosti vključuje operator `BETWEEN 3 AND 6`?

[( )] Samo številki 4 in 5.
[( )] Številke 3, 4 in 5.
[(X)] Številke 3, 4, 5 in 6 (vključeni sta začetna in končna vrednost).

Dopolni SQL stavek tako, da bo iz tabele `države` izpisal samo države iz Slovenije, Nemčije ali Italije brez uporabe operatorja `OR`:

```sql
SELECT država, prebivalstvo FROM države WHERE država [[IN]] ('Slovenija', 'Nemčija', 'Italija');