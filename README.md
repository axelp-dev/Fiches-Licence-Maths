# Fiches de Mathématiques — Licence (L1 - L3)

Recueil de fiches de révision et synthèses de cours rédigées en $\LaTeX$, couvrant les notions fondamentales des cursus de Licence de mathématiques. 

Le document global est compilé sous la forme d'un PDF unique (`main.pdf`), mais chaque unité d'enseignement peut également être compilée individuellement.

---

## 📚 Matières couvertes

| Domaine | Description & Notions clés | Dossier source | Status 
| :--- | :--- | :--- | :--- |
| **Raisonnement & Ensembles** | Logique, quantificateurs, théorie naïve des ensembles, relations, applications. | `subjects/RE/` | `Incomplet` |
| **Algèbre Linéaire** | Espaces vectoriels, applications linéaires, polynômes d'endomorphismes, réduction, espaces euclidiens. | `subjects/Algebre-Lineaire/` | `Incomplet` |
| **Algèbre : Structures** | Groupes (symétrique, quotients, actions, formule des classes), anneaux, arithmétique et corps. | `subjects/Algebre-Structures/` | `Complet` |
| **Analyse** | Dérivation, séries numériques, calcul différentiel, théorie de la mesure, intégration, équations différentielles. | `subjects/Analyse/` | `Incomplet` |
| **Topologie** | Espaces métriques, ouverts/fermés, continuité, compacité, connexité. | `subjects/Topologie/` | `Incomplet` |
| **Probabilités & Statistiques** | Espaces probabilisés, variables discrètes/continues, lois conjointes, convergences, estimation et tests. | `subjects/Probas-Stats/` | `Incomplet` |
| **Graphes & Langages** | Théorie des graphes, mots, automates finis, lemme d'Arden, grammaires algébriques, automates à piles. | `subjects/Graphes-Theorie-Langages/` | `Complet` |

---

## 🛠️ Compilation

Le projet utilise un `Makefile` pour orchestrer les compilations via `pdflatex` (ou `latexmk`).

### Prérequis

* Distribution TeX complète (`texlive-full` sur Debian/Ubuntu ou `MacTeX` sur macOS).
* Utilitaire standard `make`.

### Commandes disponibles

* **Compiler l'intégralité du recueil (`main.pdf`) :**
```bash 
make 
```

* **Supprimer les fichiers de compilation :**
```bash 
make clean
make cleanall # Supprime aussi le main.pdf
```

## 📁 Organisation du dépôt

```text 
.
├── Makefile              # Automatisation des compilations
├── main.tex              # Document maître incluant tous les modules
├── main.pdf              # Version compilée complète
├── intro.tex             # Avant-propos
├── titlepage.tex         # Page de garde
├── images/               # Schémas TikZ exportés et illustrations
└── subjects/             # Découpage modulaire par unité d'enseignement
    ├── Algebre-Lineaire/
    ├── Algebre-Structures/
    ├── Analyse/
    ├── Graphes-Theorie-Langages/
    ├── Probas-Stats/
    ├── RE/
    └── Topologie/
```

---

## 📝 Licence & Contribution

Ces notes sont mises à disposition pour un usage d'étude et de révision personnelle. Si vous relevez une coquille, une erreur de frappe ou une démonstration incomplète, n'hésitez pas à ouvrir une Issue ou à soumettre une Pull Request.
