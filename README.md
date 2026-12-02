<!--
author: Miha Baloh
email: 
language: sl
comment: Interaktivni delovni zvezek za učenje osnovnih SQL ukazov (SELECT, ALIAS, DISTINCT, WHERE, operatorji) v 2. letniku.
-->

# SQL SELECT

**Vir:** [W3Schools - SQL SELECT](https://www.w3schools.com/sql/sql_select.asp)

__Definicija__

Ključna beseda `SELECT` se uporablja za pridobivanje podatkov iz podatkovne tabele. Vrnjeni podatki so začasno shranjeni v tabeli rezultatov. Imenujemo jih tudi vrstice rezultatov.

__Teorija kode__

V tem stavku naštejemo imena stolpcev, katere bi radi prikazali, ter ime tabele, iz katere bomo črpali podatke:

```sql
SELECT stolpec1, stolpec2, ... FROM ime_tabele;
```

## Primer

Iz tabele `države` vrnemo dva stolpca.

```sql
SELECT država, regija FROM države;
```

## Naloga za vajo

Napiši SQL stavek, ki iz tabele `države` izpiše **vse** stolpce:

[[SELECT * FROM države;]]
<script>
  let input = "@input".trim().toLowerCase().replace(/\s+/g, ' ');
  input === "select * from države;" || input === "select * from države";
</script>

Napiši SQL stavek, ki iz tabele `države` vrne stolpca `država` in `prebivalstvo`:

[[SELECT država, prebivalstvo FROM države;]]
<script>
  let input = "@input".trim().toLowerCase().replace(/\s+/g, ' ');
  input === "select država, prebivalstvo from države;" || input === "select država, prebivalstvo from države";
</script>