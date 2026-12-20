# Sales dashboard

Animovaný přehled tržeb během dne pro 6 trhů (CZ, HU, SK, PL, RO, HR).
Každá karta porovnává **dnešek** (rozpracovaný), **včerejšek** a **stejný den minulý týden** – hodinově nebo kumulativně, se společnou svislou osou.

- ▶ / ❚❚ přehrát a pozastavit (mezerník), posuvník času, ← → po hodinách, rychlost 0,5–4×
- tlačítko **Teď** skočí na aktuální stav dne

Statický web bez buildu – stačí GitHub Pages z větve `main` (root).
Data jsou zatím ukázková (řádově 1 mil. € denně za všechny trhy): `data/trzby_hodinove.csv` (`trh_kod, trh, obdobi, hodina, trzby_eur`). Nahrazením tohoto souboru reálným exportem se dashboard přepne na skutečná čísla.
