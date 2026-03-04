# Analyse de Risques IT - Entreprise Superinfo

Analyse de risques complete pour l'infrastructure informatique de l'entreprise fictive Superinfo. Le projet applique une methodologie professionnelle (DSO) pour identifier, evaluer et traiter 20 risques majeurs, avec une proposition d'architecture securisee et un budget detaille.

**Contexte** : Projet realise dans le cadre du cours de Gestion des Risques (GER) a HEPIA Geneve, filiere Informatique et Systemes de Communication, 2025.

---

## Technologies et outils utilises

![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-FF3670?style=flat)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

- **Methodologie DSO** (Demarche Structuree d'analyse des risques par Objectifs)
- **LaTeX** pour la redaction du rapport
- **Mermaid** pour les diagrammes d'architecture
- **Excel** pour la matrice de risques et les evaluations

## Resultats cles

| Metrique | Valeur |
|----------|--------|
| Risques identifies | 20 |
| VLANs proposes | 10 |
| Firewall | FortiGate en haute disponibilite |
| CAPEX estime | 129'000 CHF |
| OPEX annuel estime | 40'000 CHF |

## Contenu du projet

- **Rapport d'analyse** : Identification et evaluation des risques selon la methodologie DSO
- **Matrice de risques** : Evaluation quantitative (probabilite x impact) sur Excel
- **Architecture reseau** : Proposition d'infrastructure securisee avec segmentation VLAN
- **Diagrammes** : Architecture reseau, backup, securite (generes avec Mermaid)
- **Analyse financiere** : Budget CAPEX/OPEX detaille avec sources
- **Presentation** : Slides de soutenance

## Competences demontrees

- Methodologie d'analyse de risques (ISO 27005 / DSO)
- Conception d'architecture reseau securisee
- Segmentation VLAN et politique de filtrage
- Evaluation quantitative des risques
- Chiffrage budgetaire d'un projet de securisation
- Redaction de rapport professionnel en LaTeX

## Structure du repo

```
hepia-risk-analysis-superinfo/
├── rapport/
│   ├── Rapport_GR3_Analyse_Risques_Superinfo.pdf   # Rapport final
│   ├── rapport_analyse_risques.tex                   # Source LaTeX
│   └── GR3_Risk_analysis_Superinfo.xlsx              # Matrice de risques
├── presentation/
│   └── Presentation_Superinfo_Risques.pdf            # Slides de soutenance
├── docs/
│   ├── infrastructure_documentation.md               # Documentation SI
│   └── topologie_mermaid.md                          # Diagrammes Mermaid
├── images/                                           # Diagrammes d'architecture
└── README.md
```

## Auteur

**Riad Hyseni** (Groupe GR3)
HEPIA Geneve - Gestion des Risques, 2025
