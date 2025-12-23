---
aliases:
  - Home, Index, Dashboard
tags:
cssclasses:
  - dashboard
created: 2025-11-07
updated: 2025-11-19
author: Dieu Huong Doan
status: active
---
<div style="background: linear-gradient(90deg, #1A376F 0%, #A5B8D8 100%); padding: 32px; border-radius: 16px; margin-bottom: 28px; box-shadow: 0 10px 30px rgba(0,0,0,0.15); position: relative; overflow: hidden; color:#FFFFFF;"> <div style="position:absolute; inset:-30%; background: radial-gradient(60% 60% at 85% 25%, rgba(255,255,255,0.22), transparent 60%); filter: blur(40px);"></div> <h1 style="margin: 0; font-size: 2.2em; line-height: 1.2; letter-spacing: .5px; text-shadow: 0 2px 5px rgba(0,0,0,0.2); color:#FFFFFF; border-bottom: none;"> 📊 PROJET VAULT · L'ÈRE DE LA DÉCISION STATISTIQUE </h1> <p style="margin: 10px 0 0 0; font-style: italic; opacity: 0.9; color:#FFFFFF; font-size: 1.1em;"> Analyse : Comment les statistiques guident les choix stratégiques dans un contexte de transformation numérique. </p>

<br>

<div style="margin-top:20px; display:flex; gap:12px; flex-wrap:wrap;">
    <a href="L’économétrie à l’ère du Big Data/1. Introduction.md" class="internal-link" style="text-decoration:none; padding:8px 16px; border-radius:20px; background: rgba(255,255,255,0.2); color:#FFFFFF; border:1px solid rgba(255,255,255,0.4); font-weight:600; font-size: 0.9em; backdrop-filter: blur(5px);">📌 Introduction</a>
    <a href="L’économétrie à l’ère du Big Data/2. La montée en puissance de la culture “data-driven”.md" class="internal-link" style="text-decoration:none; padding:8px 16px; border-radius:20px; background: rgba(255,255,255,0.15); color:#FFFFFF; border:1px solid rgba(255,255,255,0.3); font-weight:600; font-size: 0.9em; backdrop-filter: blur(5px);">🧭 Culture Data-Driven</a>
    <a href="L’économétrie à l’ère du Big Data/3. Methodes Applications.md" class="internal-link" style="text-decoration:none; padding:8px 16px; border-radius:20px; background: rgba(255,255,255,0.15); color:#FFFFFF; border:1px solid rgba(255,255,255,0.3); font-weight:600; font-size: 0.9em; backdrop-filter: blur(5px);">🛠️ Méthodes</a>
    <a href="L’économétrie à l’ère du Big Data/4. Défis et Considérations Éthiques.md" class="internal-link" style="text-decoration:none; padding:8px 16px; border-radius:20px; background: rgba(255,255,255,0.15); color:#FFFFFF; border:1px solid rgba(255,255,255,0.3); font-weight:600; font-size: 0.9em; backdrop-filter: blur(5px);">🔗 Défis & Éthique</a>
    <a href="About Myself.md" class="internal-link" style="text-decoration:none; padding:8px 16px; border-radius:20px; background: linear-gradient(135deg, #FF6B6B 0%, #EE5253 100%); color:#FFFFFF; border:1px solid rgba(255,255,255,0.4); font-weight:600; font-size: 0.9em; box-shadow: 0 4px 10px rgba(0,0,0,0.2);">👤 About Me</a>
</div>

</div>

## 🛠️ Zone Technique & Documentation

> [!INFO] Navigation Rapide Ce tableau de bord regroupe les éléments techniques requis pour l'évaluation.

| Composant         | Description                       | Lien                                        | Statut              |
| ----------------- | --------------------------------- | ------------------------------------------- | ------------------- |
| **Documentation** | Choix techniques, plugins & CSS   | [[Technical Documentation]]                 | 📄 Lire la doc      |
| **Vue Globale**   | Carte mentale du projet (Canvas)  | [[Project_Canvas.canvas\|Project_Canvas]]   | Project_Canvas]]    |
| **Présentation**  | Slides pour soutenance            | [[Sliders]]                                 | 📽️ Voir les slides |
| **Données**       | Base de données webscrapée        | [[Data Scraping Table]]                     | 💾 Base de données  |
| **Références**    | Sources web, articles et rapports | [[Références fondatrices de l’économétrie]] | 🔗 À compléter      |
| **Bibliographie** | Ouvrages académiques de référence | [[La bibliographie]]                        | 📚 En cours         |


## 📊 Tableau de Bord Automatique (4 Types Dataview)

### 1. Table Dynamique (Structure du Dossier)

> Affiche une table détaillée des chapitres avec date de modification.

```
TABLE without id file.link as "Chapitre", file.mtime as "Dernière Modif", file.size as "Taille"
FROM "L’économétrie à l’ère du Big Data"
SORT file.name ASC
```

### 2. Requête de Liste (Nouveaux Fichiers)

> Liste simple des fichiers créés récemment (Type: LIST).

```
LIST 
FROM ""
WHERE file.cday >= date(today) - dur(30 days)
SORT file.cday DESC
LIMIT 5
```

### 3. Suivi des Tâches (To-Do List)

> Récupère automatiquement toutes les cases à cocher non terminées dans le vault (Type: TASK).

```
TASK
WHERE !completed
LIMIT 5
```

### 4. Agrégation de Données (Statistiques)

> Compte le nombre de notes par dossier pour voir la répartition du travail (Type: AGGREGATION/GROUP BY).

```
TABLE length(rows) as "Nombre de Notes"
FROM ""
WHERE file.folder != ""
GROUP BY file.folder
SORT length(rows) DESC
```

## 📖 Aperçu du Contenu

### 📌 [[L’économétrie à l’ère du Big Data/1. Introduction.md|1. Introduction]]

<div style="padding: 20px; border-left: 4px solid #1A376F; background: #F8F9FA; border-radius: 0 8px 8px 0; margin-bottom: 20px; color: #333;"> <p style="margin-top: 0;">Dans un monde où les entreprises génèrent et collectent des volumes de données sans précédent, les statistiques jouent un rôle central dans la transformation numérique.</p> <div style="display: flex; gap: 20px; align-items: center; flex-wrap: wrap;"> <div style="flex: 1; min-width: 300px;"> <!-- Đã sửa lại đúng tên file gốc có khoảng trắng --> <img src="img/Raw Data to Strategy.jpg" alt="Data Strategy" style="width: 100%; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);"> </div> <div style="flex: 1;"> <strong style="color:#1A376F;">Le Paradoxe des Données :</strong>

Disposer de plus de données ne signifie pas automatiquement prendre de meilleures décisions. Sans une interprétation rigoureuse, les données peuvent être trompeuses. </div> </div> </div>

### 🧭 [[L’économétrie à l’ère du Big Data/2. La montée en puissance de la culture “data-driven”.md|2. Culture Data-Driven]]

<div style="padding: 20px; border: 1px solid #E0E0E0; border-radius: 8px; background: #FFFFFF; margin-bottom: 20px; box-shadow: 0 2px 8px rgba(0,0,0,0.05); color: #333;"> <p style="margin-top: 0;">Passage de l'intuition à la décision objective.</p> <h4 style="margin: 10px 0; color: #1A376F;">Les 3 Piliers :</h4> <ul style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; padding: 0; list-style: none; margin: 0;"> <li style="background: #F0F4F8; padding: 10px; border-radius: 6px;">💻 <strong>Technologie</strong>

<span style="font-size: 0.9em; color: #555;">Warehouses, Cloud, BI</span></li> <li style="background: #F0F4F8; padding: 10px; border-radius: 6px;">👥 <strong>Humain</strong>

<span style="font-size: 0.9em; color: #555;">Data literacy, Formation</span></li> <li style="background: #F0F4F8; padding: 10px; border-radius: 6px;">🏢 <strong>Organisation</strong>

<span style="font-size: 0.9em; color: #555;">Data Analysts, CDO</span></li> </ul> </div>

### 🛠️ [[L’économétrie à l’ère du Big Data/3. Methodes Applications.md|3. Méthodes & Applications]]

|Méthode|Application Stratégique|
|---|---|
|**A/B Testing**|Optimisation UX et Conversion|
|**Régression**|Prévision de la Demande & Anti-Churn|
|**Clustering**|Segmentation Client & Personnalisation|

### 🔗 [[L’économétrie à l’ère du Big Data/4. Défis et Considérations Éthiques.md|4. Défis & Éthique]]

> [!WARNING] Points de Vigilance
> 
> - **Qualité** : "Garbage In, Garbage Out"
>     
> - **Biais** : Reproduction des discriminations
>     
> - **Boîte Noire** : Manque d'interprétabilité
>     
> - **RGPD** : Confidentialité et consentement
>     

<div style="text-align:center; font-size: 0.85em; color: #888; margin-top: 40px; border-top: 1px solid #EEE; padding-top: 20px;"> <p style="margin-bottom: 5px;">Dernière mise à jour du Vault : 20/11/2025</p> <p>© 2025 Doan Dieu Huong · Projet Universitaire - Licence 3</p> </div>