# 📘 Rapport de stage de fin d'études — Executive Decision Tracking

Ce dossier contient le **rapport LaTeX** du PFE. Structure inspirée du rapport
de référence `Rapport Ahmed lemana.pdf`.

## 🗂️ Organisation

```
reporting/
├── INFOS_A_REMPLIR.md      ← 📝 COMMENCE ICI : remplis tes infos
├── main.tex                ← fichier maître (à compiler)
├── references.bib          ← bibliographie (optionnelle)
├── figures/                ← tes images : logos, diagrammes, captures
└── tex/
    ├── variables.tex       ← métadonnées (nom, entreprise, année…)
    ├── pagedegarde.tex     ← couverture
    ├── preliminaires.tex   ← dédicace, remerciements, résumé, abstract
    ├── introduction.tex
    ├── chapitre1.tex       ← Cadre général
    ├── chapitre2.tex       ← Étude fonctionnelle
    ├── chapitre3.tex       ← Technologies et outils
    ├── chapitre4.tex       ← Implémentation
    ├── conclusion.tex
    └── annexes.tex
```

## ✍️ Méthode de travail

1. Remplir `INFOS_A_REMPLIR.md` (ou répondre aux questions de Claude).
2. Déposer les images dans `figures/` (logos, diagrammes UML, captures d'écran).
3. Claude reporte les infos dans les fichiers `.tex` et décommente les figures.
4. Compiler pour générer le PDF.

## ▶️ Comment compiler le PDF

### Option A — Overleaf (recommandé, aucune installation)
1. Aller sur <https://www.overleaf.com> → créer un compte gratuit.
2. *New Project* → *Upload Project* → compresser le dossier `reporting/` en `.zip`
   et le téléverser (ou glisser les fichiers).
3. Dans Overleaf, ouvrir `main.tex` et cliquer sur **Recompile**.
4. Régler le compilateur sur **pdfLaTeX** (Menu → Settings) si besoin.

### Option B — En local
Installer une distribution LaTeX puis compiler :
```bash
# Installation (Ubuntu/Debian)
sudo apt install texlive-full latexmk

# Compilation
cd reporting
latexmk -pdf main.tex      # gère automatiquement les passages multiples
# ou : pdflatex main.tex  (lancer 2 fois pour la table des matières)
```

Le PDF final sera `main.pdf`.
</content>
