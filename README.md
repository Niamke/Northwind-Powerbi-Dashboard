\# 🛒 Dashboard Northwind - PostgreSQL \& Power BI



Ce projet consiste en la création d'un tableau de bord analytique basé sur la célèbre base de données \*\*Northwind\*\*. Les données sont stockées localement dans \*\*PostgreSQL\*\* et visualisées dans \*\*Power BI\*\*.



\## 🏗️ Architecture du Projet



\* \*\*Source de données\*\* : PostgreSQL (Instance locale).

\* \*\*Mode de connexion\*\* : Direct Query / Import (via connecteur PostgreSQL).

\* \*\*Versionnement\*\* : Projet Power BI enregistré au format `.pbip` pour un suivi précis via Git.



\## 📊 Analyses \& Mesures DAX



Le dashboard inclut des indicateurs clés de performance (KPI) développés sur mesure :

\* \*\*Calculs de rentabilité\*\* : Marges et taux de marge calculés dynamiquement.

\* \*\*Analyses en pourcentage\*\* : Utilisation de la fonction `DIVIDE` pour des taux de croissance et des parts de marché fiables.

\* \*\*Comptage distinct\*\* : Analyse du nombre de clients uniques et de produits par catégorie.

\* \*\*Gestion des données\*\* : Optimisation des mesures pour ignorer ou traiter les valeurs vides (BLANK).







\## 📁 Structure des fichiers



\- `Northwind.pbip` : Fichier principal du projet Power BI.

\- `/Northwind.Dataset` : Définitions des tables, relations et mesures DAX.

\- `/Northwind.Report` : Configuration des visuels et de la mise en page.

\- `.gitignore` : Configuré pour exclure les données lourdes et ne conserver que la structure.



\## 🛠️ Installation



1\. S'assurer que la base de données \*\*Northwind\*\* est installée sur votre instance PostgreSQL locale.

2\. Ouvrir le fichier `.pbip` avec Power BI Desktop.

3\. Modifier les paramètres de la source de données pour pointer vers votre `localhost`.



\---

\*Projet réalisé dans le cadre de l'apprentissage du DAX et de l'ingénierie de données avec PostgreSQL.\*

