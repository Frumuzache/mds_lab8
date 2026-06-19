# Lab 8 — Lista de screenshot-uri

Cerința explicită pentru acest laborator: "Aratati panoul de actions pentru
teste, deploymentul de pagina web cu link-ul vizibil in bara de URL." Trebuie
deci create efectiv un repo GitHub și parcurs fluxul complet — fișierele din
acest folder sunt deja pregătite pentru push.

1. **Exercise 1 ("Hello World")**
   - Tab-ul **Actions** din GitHub arătând workflow-ul `ci` rulat cu succes
     (verde) după primul push, cu pasul `echo "Hello from $(uname -a)"`
     expandat, vizibil în log.

2. **Exercise 2 (teste în CI)**
   - Tab-ul **Actions** cu job-ul `test` verde, log-ul expandat la pasul
     `pytest -q` arătând `4 passed` (sau câte teste sunt la acel commit).
   - Tab-ul **Actions** cu un run **roșu/failed** după ce comentezi linia
     `if b == 0: raise ValueError(...)` din `calc.py` — arată eroarea
     `ZeroDivisionError` necapturată în log.
   - Tab-ul **Actions** din nou verde după ce restaurezi linia.

3. **Exercise 3 (lint + branch protection)**
   - Settings → Rules → Rulesets, arătând ruleset-ul "protect main" creat
     (cu "Require pull request", "Require status checks", target `main`).
   - Pagina Pull Request cu CI **roșu** (eroare `ruff` F401 pentru
     `import os` nefolosit) și butonul de merge **blocat/gri**.
   - Aceeași pagină PR după eliminarea importului, cu CI **verde** și
     butonul de merge disponibil.

4. **Exercise 4 (CD pe GitHub Pages)**
   - Settings → Pages, arătând Source = "GitHub Actions".
   - Tab-ul **Actions** cu workflow-ul `deploy` rulat cu succes (job-urile
     `build` și `deploy` ambele verzi).
   - **Bara de URL a browserului** arătând adresa live de pe GitHub Pages
     (`https://<user>.github.io/<repo>/`) cu pagina afișând lista de cărți
     din `data.json`.
   - Pagina PR cu testul stricat (`test_broken`) arătând CI roșu și merge
     blocat, confirmând că site-ul live nu s-a schimbat.
