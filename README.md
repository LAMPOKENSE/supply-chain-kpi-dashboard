# 📊 Tableau de bord KPI — Supply Chain (Mode & Beauté)

Projet personnel d'entraînement : transformer un jeu de données brut en un véritable tableau de bord de pilotage logistique, structuré selon la méthode **DMAIC** (Six Sigma).

![Aperçu du dashboard](Post_LinkedIn_KPI.png)

---

## 🎯 Objectif

À partir d'un dataset réel trouvé sur **Kaggle** (chaîne d'approvisionnement d'une start-up cosmétique — 100 références, 5 fournisseurs, 3 catégories), construire des indicateurs de performance fiables et en tirer un diagnostic actionnable.

## 🔑 Démarche & enseignement clé

Le cours-type demande un *Taux de Service* et un *Taux de Rupture*. Or ce dataset **ne contient ni dates de livraison ni statut de commande** : ces KPIs ne sont pas calculables tels quels.

➡️ Plutôt que de forcer les données, j'ai **adapté honnêtement les indicateurs** à ce qui était réellement mesurable — une compétence essentielle en analyse de données.

## 📈 Les 4 KPIs retenus

| KPI | Valeur | Statut |
|---|---|---|
| Conformité qualité | **23 %** | 🔴 Critique (objectif > 95 %) |
| Non-conformité | **36 %** | 🔴 Critique (seuil < 5 %) |
| Délai de livraison moyen | **16 j** | 🔵 Acceptable (norme 10–20 j) |
| Taux de défaut moyen | **2,28 %** | 🟢 Bon (seuil < 5 %) |

## 🔍 Diagnostic

Le maillon faible n'est ni le produit ni les délais, mais un **contrôle qualité non fiabilisé** : 41 % des inspections sont encore « En attente », et la qualité varie fortement selon les fournisseurs.

## 🧭 Structure DMAIC du dashboard

**D**éfinir → **M**esurer → **A**nalyser → **I**nnover → **M**aîtriser

## 🛠️ Contenu du dépôt

- `KPI_Dashboard_DMAIC.xlsx` — le classeur complet (Dashboard, Données brutes, Graphiques, Dictionnaire) — 100 % formules dynamiques
- `Post_LinkedIn_KPI.png` — visuel de synthèse

## 🧰 Outils

Microsoft Excel (COUNTIF, COUNTIFS, AVERAGEIF, SUMIF, graphiques) · données issues de Kaggle.

---

*Données : [Supply Chain Dataset — Kaggle](https://www.kaggle.com/). Projet réalisé à des fins d'entraînement personnel.*
