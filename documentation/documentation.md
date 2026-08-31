# 📄 Spécifications Techniques & Dictionnaire de Données — Daikibo Telemetry Analysis

Cette documentation détaille la structure des données IoT utilisées dans le projet, le modèle de données élaboré dans Tableau Desktop/Public, ainsi que les règles de calcul appliquées pour construire le tableau de bord décisionnel.

---

## 🗂️ Dictionnaire de Données (Dataset Bruts)

Le jeu de données principal `daikibo-telemetry-data.json` est structuré selon les dimensions et mesures suivantes :

| Nom du Champ | Type de Donnée | Description / Rôle Métier |
| :--- | :--- | :--- |
| **`Device ID`** | Chaîne (`String`) | Identifiant unique de chaque équipement industriel. |
| **`Device Type`** | Chaîne (`String`) | Catégorie de machine (ex: *LaserCutter*, *LaserWelder*, *HeavyDutyDrill*, etc.). |
| **`Document Index`** | Entier (`Integer`) | Index automatique attribué lors de l'ingestion JSON. |
| **`Status`** | Chaîne (`String`) | État de santé de l'appareil (`healthy` vs `unhealthy`). |
| **`Area`** | Chaîne (`String`) | Zone géographique globale du parc industriel. |
| **`City`** | Géographique | Ville d'implantation de l'usine (ex: *Osaka*, *Tokyo*, *Berlin*, *Shenzhen*). |
| **`Country`** | Géographique | Pays hébergeant le site industriel. |
| **`Factory`** | Chaîne (`String`) | Nom officiel de l'usine Daikibo. |
| **`Section`** | Chaîne (`String`) | Division interne de l'usine (ex: `section-1` à `section-4`). |
| **`Temperature`** | Numérique (`Continuous`) | Relevé de température ambiante/machine au moment du signal. |
| **`Timestamp`** | Entier (`BigInt`) | Horodatage Unix en millisecondes. |

---

## 📐 Règles de Gestion & Champs Calculés dans Tableau

### 1. Mesure d'Inaptitude Opérationnelle (`Unhealthy`)
* **Raison métier :** Quantification binaire pondérée de la panne pour agrégations et ratios.
* **Formule Tableau :**
  ```tableau
  IF [Status] = 'unhealthy' THEN 10 ELSE 0 END
  2. Conversion Temporelle (data telemetry)
Raison métier : Le Timestamp brut en millisecondes dépassait les limites du moteur SQL/Tableau.

Formule Tableau :

Extrait de code
DATEADD('second', INT([Timestamp] / 1000), #1970-01-01#)
3. Discrétisation de la Température (Temperature (classe))
Raison métier : Création d'un groupe de compartiments (Bins) de taille 1°C pour visualiser la corrélation entre les paliers de température et la fréquence d'arrêt machine sans effondrement de ligne.

📊 Vues & Composants du Tableau de Bord
Downtime trend : Évolution temporelle (Jour) des événements Unhealthy.

Downtime per Factory : Répartition en pourcentage des arrêts par usine.

Downtime per Machine : Part d'indisponibilité générée par type de machine.

Section breakdown : Graphique à barres empilées décomposant les équipements défaillants par section.

Temperature risk : Distribution des pannes par compartiment de température.