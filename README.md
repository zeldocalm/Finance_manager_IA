# Finance_manager_IA
AROT FINANCE INTELLIGENCE

Intelligent Financial Management, Accounting Analysis & Reporting Platform


<p align="center">
  <img
    src="arot-finance-cover.png"
    alt="AROT Finance Intelligence - Financial Management and Reporting"
    width="100%"
  />
</p>

<h1 align="center">AROT FINANCE INTELLIGENCE</h1>

<p align="center">
  <strong>Solution intelligente de pilotage financier,
  d'analyse comptable et de reporting.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python" />
  <img src="https://img.shields.io/badge/Sage-100%20V15-orange" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite" />
  <img src="https://img.shields.io/badge/Platform-Windows-blue?logo=windows" />
  <img src="https://img.shields.io/badge/Currency-MGA-green" />
</p>

---

## Financial Management & Business Intelligence

AROT FINANCE INTELLIGENCE centralise les données comptables de Sage 100 V15 pour faciliter le contrôle financier, le suivi budgétaire et l'analyse de la performance.

### Key Features

- General Trial Balance
- General Ledger
- Income Statement
- VAT Analysis
- Cash Flow Monitoring
- Budget Forecasting
- Financial Reporting
- Financial Analysis (FRNG, BFR, TN and Financial Ratios)



<p align="center">
  <em>AROT — Finance, Accounting & Management Intelligence</em>
</p>








AROT FINANCE INTELLIGENCE est une solution informatique de pilotage financier développée en Python. Elle permet de centraliser les données comptables issues de Sage 100 Comptabilité V15, de les analyser dans une base de données indépendante et de produire des tableaux de bord financiers, des états comptables et des rapports de gestion.

Le projet vise à faciliter le travail des responsables administratifs et financiers (RAF), directeurs administratifs et financiers (DAF), chefs comptables, contrôleurs de gestion et dirigeants d'entreprise.

1. Présentation générale

Caractéristique

Description

Nom du projet

AROT FINANCE INTELLIGENCE

Organisation

AROT

Domaine

Finance, comptabilité et intelligence de gestion

Année comptable cible

2026

Devise

Ariary (MGA)

Source comptable

Sage 100 Comptabilité V15

Langage principal

Python

Interface graphique

Tkinter / ttk

Base analytique

SQLite

Connexion Sage

ODBC / pyodbc

Système cible

Windows 64 bits avec environnement Python 32 bits pour le pilote Sage

Architecture

Application desktop avec synchronisation comptable en lecture seule

2. Objectifs du projet

Automatiser la récupération des données comptables depuis Sage 100.

Centraliser les comptes, journaux et écritures comptables.

Faciliter le contrôle des mouvements débit et crédit.

Produire une balance générale et un grand livre.

Analyser les charges, les produits et la TVA.

Comparer les prévisions budgétaires avec les réalisations.

Améliorer le suivi de la trésorerie.

Préparer les indicateurs d'analyse financière : FRNG, BFR, trésorerie nette et ratios financiers.

Faciliter la prise de décision financière et stratégique.

3. Architecture technique

                 SAGE 100 COMPTABILITÉ V15
                            |
                       SAGE ODBC
                            |
                         PYODBC
                            |
                  SYNCHRONISATION PYTHON
                            |
                  BASE ANALYTIQUE SQLITE
                    AROT_FINANCE.db
                            |
                 APPLICATION PYTHON TKINTER
                            |
       +--------------------+--------------------+
       |                    |                    |
  COMPTABILITÉ          BUDGET              ANALYSE
       |                    |                    |
  Balance générale     Prévisionnel          FRNG
  Grand livre          Réalisations          BFR
  Compte résultat      Écarts                TN
  Balance TVA          Reporting             Ratios
  Trésorerie

Principe de sécurité : Sage 100 reste la source comptable officielle. L'application Python interroge les données en lecture seule. Les budgets et les données analytiques sont enregistrés dans SQLite, sans modifier les écritures de Sage.

4. Modules fonctionnels

4.1 Dashboard principal

Vue synthétique des comptes disponibles.

Nombre de journaux comptables.

Nombre d'écritures synchronisées.

Historique et état de synchronisation.

Accès centralisé aux différents modules financiers.

Actualisation des indicateurs.

4.2 Balance générale

Consultation des comptes comptables.

Recherche par numéro ou intitulé.

Filtrage par période.

Total des mouvements débiteurs.

Total des mouvements créditeurs.

Solde débiteur et solde créditeur.

Contrôle de l'équilibre comptable.

Exportation des résultats au format CSV.

Capture d'écran :



4.3 Grand livre

Consultation des mouvements par compte.

Affichage des dates et journaux.

Numéros de pièces comptables.

Libellés des opérations.

Mouvements débit et crédit.

Calcul du solde progressif sur la période sélectionnée.

Filtrage par compte, journal et période.

Capture d'écran :



4.4 Compte de résultat

Analyse des comptes de charges de classe 6.

Analyse des comptes de produits de classe 7.

Total des charges.

Total des produits.

Résultat provisoire de la période.

Exportation des données.

4.5 Balance TVA

Identification des comptes de TVA déductible.

Identification des comptes de TVA collectée.

Paramétrage des comptes TVA.

Préparation du suivi de la TVA.

Possibilité d'adapter les correspondances aux subdivisions de comptes présentes dans Sage.

Comptes de référence configurables :

4456 : TVA déductible.

4457 : TVA collectée.

La détermination des montants et des déclarations fiscales nécessite la validation des correspondances et des écritures de TVA.

Capture d'écran :



4.6 Trésorerie

Analyse des mouvements de banque et de caisse.

Identification des encaissements et décaissements.

Suivi des flux financiers.

Calcul des flux nets sur la période.

Exportation des données au format CSV.

Le solde réel de trésorerie nécessite la prise en compte des soldes d'ouverture et des comptes de trésorerie concernés.

4.7 Budget prévisionnel

Module de préparation et de suivi budgétaire indépendant de Sage.

Fonctionnalités :

Création des prévisions mensuelles.

Enregistrement des recettes prévisionnelles.

Enregistrement des dépenses prévisionnelles.

Classement par catégories.

Consultation des prévisions annuelles.

Comparaison prévisions et réalisations.

Calcul des écarts budgétaires.

Exportation des budgets au format CSV.

Les prévisions sont conservées dans SQLite et ne sont pas enregistrées dans Sage.

Capture d'écran :



4.8 Reporting financier

Synthèse des prévisions budgétaires.

Analyse des réalisations comptables.

Suivi des recettes et dépenses.

Analyse des écarts.

Indicateurs de performance.

Visualisations graphiques.

Synthèse annuelle et mensuelle.

Les réalisations sont calculées à partir des écritures comptables synchronisées. Les comparaisons par catégorie nécessitent un paramétrage comptable complémentaire.

Capture d'écran :



4.9 Analyse financière

Module destiné à préparer l'analyse de la structure financière et de l'équilibre financier de l'entreprise.

Indicateurs ciblés :

Indicateur

Formule

FRNG

Ressources stables - Emplois stables

BFR

Actif circulant d'exploitation - Passif circulant d'exploitation

Trésorerie nette

FRNG - BFR

Liquidité générale

Actif circulant / Dettes à court terme

Autonomie financière

Capitaux propres / Total bilan

Le calcul fiable de ces indicateurs nécessite les soldes de bilan, les comptes d'ouverture et une classification validée des comptes comptables.



<h2 align="center">APPLICATION SCREENSHOTS</h2>
<p align="center">
  Découvrez les principales interfaces d'AROT FINANCE INTELLIGENCE.
</p>

---

<h3 align="center">1. Dashboard principal</h3>
<p align="center">
  <img src="docs/screenshots/dashboard.png"
       alt="Dashboard AROT Finance Intelligence"
       width="100%" />
</p>

<h3 align="center">2. Balance générale</h3>
<p align="center">
  <img src="docs/screenshots/balance.png"
       alt="Module Balance générale"
       width="100%" />
</p>

<h3 align="center">3. Balance TVA</h3>
<p align="center">
  <img src="docs/screenshots/balance_tva.png"
       alt="Module Balance TVA"
       width="100%" />
</p>

<h3 align="center">4. Budget prévisionnel</h3>
<p align="center">
  <img src="docs/screenshots/budget.png"
       alt="Module Budget prévisionnel"
       width="100%" />
</p>

<h3 align="center">5. Reporting financier</h3>
<p align="center">
  <img src="docs/screenshots/reporting.png"
       alt="Module Reporting financier"
       width="100%" />
</p>

<h3 align="center">6. Analyse financière</h3>
<p align="center">
  <img src="docs/screenshots/analyse_financiere.png"
       alt="Module Analyse financière"
       width="100%" />
</p>

---

<p align="center">
  <strong>AROT FINANCE INTELLIGENCE</strong><br/>
  Financial Management • Accounting • Business Intelligence
</p>




Capture d'écran :



5. Technologies utilisées

Technologie

Utilisation

Python 3.12 (32 bits)

Environnement de connexion au pilote Sage

Tkinter

Interface graphique desktop

ttk

Composants d'interface

SQLite3

Stockage analytique local

PyODBC

Connexion ODBC à Sage

Sage ODBC Driver

Accès aux données comptables

SQL

Requêtes et traitements de données

CSV

Exportation des états financiers

Git / GitHub

Versionnement et documentation


 Installation et configuration

Prérequis

Windows.

Python 3.12 32 bits pour le pilote Sage ODBC utilisé.

Sage 100 Comptabilité V15.

Pilote Sage ODBC installé et configuré.

SQLite3.

Git.
