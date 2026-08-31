# 📊 Daikibo Telemetry & Operational Performance Analysis — Deloitte Simulation

![Tableau Public](https://img.shields.io/badge/Tableau-Public-orange?logo=tableau)
![Domain](https://img.shields.io/badge/Domain-IoT%20%26%20Telemetry%20Analytics-blue)
![Certification](https://img.shields.io/badge/Certification-Deloitte%20Job%20Simulation-green)

Ce dépôt rassemble l'analyse des données de télémétrie industrielle de l'entreprise **Daikibo**, réalisée dans le cadre de la simulation professionnelle **Data Analytics Job Simulation par Deloitte** (plateforme Forage).

L'objectif principal est d'identifier les facteurs de risque d'arrêt machine (*downtime*), de mesurer la performance globale des usines et de proposer des insights décisionnels exploitables.

---

## 📁 Arborescence du Projet

```text
daikibo_telemetry_analysis/
├── certification/
│   └── Data Analytics Job Simulation.pdf   # Attestation / Certificat Deloitte
├── data/
│   ├── daikibo-telemetry-data.json.zip     # Jeu de données brut de télémétrie (IoT)
│   └── Task 5 Equality Table.xlsx          # Fichier complémentaire (Audit RH)
├── documentation/
│   └── documentation.md                    # Spécifications & notes d'analyse
├── img/                                    # Captures des feuilles et dashboards
│   ├── downtime_per_factory.png
│   ├── downtime_per_machine.png
│   ├── downtime_trend.png
│   ├── global_dashboard.png
│   ├── main_dashboard.png
│   ├── section_breakdown.png
│   └── temperature_risk.png
├── tableau/
│   └── Deloitte telemetry dashboard.twbx   # Fichier Tableau Packagé (.twbx)
│   └── media.mp4                           # Vidéo de présentation du dashboard
├── .gitignore
├── LICENSE
└── README.md

🎯 Problématique Métier
L'entreprise internationale Daikibo subit des pannes récurrentes sur ses équipements industriels. Les données IoT collectées nécessitent une structuration et un traitement analytique afin de répondre à 4 questions clés :

Localisation : Quelles sont les usines enregistrant les plus fortes pertes d'opérabilité ?

Matériel : Quels types de machines sont responsables des temps d'arrêt majoritaires ?

Composants & Sections : Dans quelles sections d'usine les pannes sont-elles concentrées ?

Tendance & Corrélation : Quel est l'impact de la température ambiante et de l'évolution temporelle sur l'état (Status) des appareils ?

🛠️ Traitements & Champs Calculés dans Tableau
Pour mener à bien cette étude, plusieurs transformations logiques ont été appliquées dans Tableau :

Mesure d'Indisponibilité (Unhealthy) :
Création d'un champ calculé binaire affectant une valeur pondérée lorsque l'appareil bascule en dysfonctionnement :

Extrait de code
IF [Status] = 'unhealthy' THEN 10 ELSE 0 END
Conversion du Timestamp Unix (data telemetry) :
Les horodatages bruts étant exprimés en millisecondes Unix (ex: 1620258000000), leur conversion directe générait des erreurs de dépassement d'intervalle. Un champ calculé temporel a été créé :

Extrait de code
DATEADD('second', INT([Timestamp] / 1000), #1970-01-01#)
Segmentation Thermique (Temperature risk) :
Regroupement de la température en compartiments continus de 1°C (Bins / Classes) pour éviter la sur-agrégation et analyser précisément la corrélation température/pannes.

📈 Insights Clés de l'Analyse
Vulnérabilité Équipement : Les LaserWelder (46,60 %) et les LaserCutter (41,75 %) concentrent à eux seuls plus de 88 % des pannes totales du parc.

Répartition Géographique : L'usine Daikibo Factory Seiko (Osaka) enregistre la plus forte indisponibilité (46,60 %), suivie de près par Daikibo Shenzhen (40,78 %).

Sections Sensibles : Les pannes se focalisent quasi exclusivement sur la section-4 et la section-3, qui hébergent les découpeuses et soudeuses laser.

Pics Temporels : L'analyse temporelle continue révèle deux pics critiques d'arrêts d'équipements sur la première semaine de mai 2021 (particulièrement le 2 mai et le 5 mai).

🔗 Démo Interactive & Certification
📊 Tableau Public : [Consulter le Tableau de Bord Interactif][LIEN_TABLEAU_PUBLIC]

📜 Certification : Le certificat officiel est disponible dans le dossier certification/Data Analytics Job Simulation.pdf.

--------------------------------------
Mouhamadou Andalla Mbaye
m.andalla.mbaye@gmail.com
mouhamadouandalla.mbaye@unchk.edu.sn
mouhamadou.mbaye_221794@groupeiam.com