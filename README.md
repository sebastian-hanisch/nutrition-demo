# 🥗 Ernährungsoptimierung

Interaktive Demo zur Ernährungsoptimierung: Aus einer Beispiel-Ist-Ernährung werden Lebensmittelmengen so angepasst, dass Kalorien- und Makronährstoffziele erreicht werden — mit möglichst geringer Abweichung von den gewohnten Mengen.

**[→ Demo live ausprobieren](https://sebastianhanisch-nutrition-demo.streamlit.app/)**

## Worum geht's?

Angeregt durch Schäfer et al. (2025, PLOS ONE), *"A methodological framework for deriving the German food-based dietary guidelines 2024"* — die Methodik hinter dem Update der offiziellen deutschen Ernährungsempfehlungen. Dort wird Diätoptimierung (Zielprogrammierung / Goal Programming) genutzt: Lebensmittelgruppen als Entscheidungsvariablen, Minimierung der Abweichung von der beobachteten Ist-Ernährung, mit Nährstoffzielen als weichen Zielen und Mindest- und Höchstmengen als Nebenbedingungen, verglichen über vier Zielfunktionstypen (linear/quadratisch × absolut/relativ). Die Demo vereinfacht das: Die Nährstoffvorgaben sind harte Nebenbedingungen, Mindestmengen je Lebensmittel gibt es nicht.

Kernthema der Demo: **wie stark verändert allein die Form der Zielfunktion die Lösung**, obwohl alle Nebenbedingungen identisch bleiben? Linear (L1-artig) liefert dünnbesetzte Lösungen — wenige, aber größere Änderungen, die meisten Lebensmittel bleiben unverändert. Quadratisch (L2-artig) verteilt die Anpassung auf viele Lebensmittel. Strukturell identisch mit der Sparsamkeits-Eigenschaft von LASSO gegenüber Ridge Regression — und exakt der Effekt, den das Originalpaper empirisch beobachtet hat (linear-relative Modelle ließen 206–218 von 255 Lebensmittelgruppen unverändert, quadratisch-absolute nur 7–8).

## Methodik

- Vier Zielfunktionstypen im direkten Vergleich: linear/quadratisch × absolut/relativ, alle unter identischen Nährstoff- und Mengen-Nebenbedingungen (in der Demo hart)
- Reale Einzel-Lebensmittel (25 Stück) statt aggregierter FoodEx2-Gruppen — didaktisch näher an Ernährungs-/Fitness-Alltagsfragen
- Ziel-Presets (Abnehmen/Erhaltung/Muskelaufbau) leiten Kalorien-/Makroziele aus Körpergewicht ab (grobe Fitness-Faustregeln, keine medizinische Beratung)
- Lineare Varianten: SciPy `linprog` (HiGHS). Quadratische Varianten: SciPy `minimize` (SLSQP, trust-constr als Fallback)
- Vergleichskennzahlen angelehnt an das Originalpaper: Summe absoluter und mittlere relative Änderung (Referenz wie in den relativen Zielfunktionen mindestens 20 g), Anzahl unverändert/gestiegen/gesunken/verschwunden
- PDF-Export, Permalink
- Mathematische Herleitung (inkl. Bezug zu L1/L2-Regularisierung) im Expander „Mathematische Formulierung“

## Lokal ausführen

```bash
pip install -r requirements-dev.txt
streamlit run app.py
```

Tests: `pytest tests/ -v`

---

Diese Demo ist Teil des Portfolios von [Sebastian Hanisch](https://sebastianhanisch.net) – Operations Research und Machine Learning ([Über mich](https://sebastianhanisch.net/ueber-mich.html)). Mehr zu den Demos: [Interaktive Demos](https://sebastianhanisch.net/demos.html).
