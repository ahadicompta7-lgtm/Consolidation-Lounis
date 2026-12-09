# Consolidation-Lounis

![Statut](https://img.shields.io/badge/Statut-Actif-brightgreen)
![Référentiel](https://img.shields.io/badge/Référentiel-SCF%20Algérie-blue)
![ERP](https://img.shields.io/badge/ERP-PCCOMPTA-informational)

Espace de travail, de modélisation et d'archivage dédié au pilotage financier, à la consolidation multi-entités, au cadrage fiscal (TVA / G50), au rapprochement bancaire et au suivi des dossiers d'importation conformément au **Système Comptable Financier (SCF Algérie)**.

---

## 📋 Présentation

La gestion financière multi-entités et le traitement de volumes importants d'écritures comptables exigent une structuration rigoureuse des données entre l'ERP **PCCOMPTA**, les relevés bancaires et les états fiscaux. Le dépôt **Consolidation-Lounis** centralise les modèles d'analyse, les règles d'audit, les scripts d'automatisation et les trames de restitution prêts pour le contrôle interne et les comités bancaires.

---

## 🚀 Domaines Couverts

* **📊 Consolidation Financière Multi-Entités :**
  * Agrégation des balances générales PCCOMPTA et harmonisation des états financiers (Bilan actif/passif, TCR consolidé).
  * Analyse des balances âgées clients (classe 41) et fournisseurs (classe 40) par tranches d'échéance (30 / 60 / 90 jours).
  * Suivi des stocks (classe 3), identification des stocks dormants et analyse de la structure d'endettement (Passif courant / non courant).
* **🧾 Déclarations Fiscales & Cadrage TVA (G50 / TCR) :**
  * Calcul et contrôle de la TVA collectée sur encaissements (comptes 411 / 4457) et apurement de la TVA déductible (4456).
  * Rapprochement fiscalo-comptable entre le Chiffre d'Affaires du TCR (comptabilité d'engagement) et le Chiffre d'Affaires déclaré sur G50.
  * Vérification des droits de timbre et génération des écritures d'opérations diverses (O/D) de liquidation.
* **🏦 Rapprochement Bancaire Automatisé (Comptes 512) :**
  * Pointage et lettrage automatisés entre les grands livres comptables PCCOMPTA et les relevés bancaires.
  * Détection des suspens (chèques en circulation, virements en cours), identification des commissions ou agios omis et édition des écritures de régularisation.
* **🚢 Gestion & Coût de Revient des Dossiers d'Importation :**
  * Suivi des engagements bancaires et règlements internationaux (CREDOC, remises documentaires, déblocages et financements).
  * Calcul du prix de revient complet (factures fournisseurs en devises, fret, assurance, droits et taxes D10, frais d'approche) et cadrage avec les bons de réception (BR).

---

## 🛠️ Stack Technique & Outils

* **Comptabilité & Paie :** PCCOMPTA / PCPAIE
* **Tableurs & Reporting :** Microsoft Excel (classeurs multi-onglets dynamiques)
* **Automatisation & Traitement de données :** Python (`pandas`, `openpyxl`), scripts batch Windows (`.bat`), MarkItDown (`.md`)
* **Base de données :** SQL Server / Microsoft Access

---

## 📂 Structure Type des Travaux

```text
Consolidation-Lounis/
├── README.md                  # Documentation générale du dépôt
├── consolidation/             # Modèles et états financiers consolidés
├── fiscalite-g50/             # Cadrage TCR / G50 et états préparatoires TVA
├── rapprochement-bancaire/    # États de rapprochement 512 et scripts de pointage
└── dossiers-importation/      # Calculs de prix de revient, D10 et suivi CREDOC
