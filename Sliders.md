---
theme: beige
transition: slide
highlightTheme: github
css: |
  /* Custom Font Settings for Academic Look */
  .reveal h1, .reveal h2, .reveal h3, .reveal h4 {
    font-family: 'Garamond', 'Palatino Linotype', serif !important;
    text-transform: none !important;
    color: #4e342e !important;
  }
  .reveal p, .reveal li, .reveal table {
    font-family: 'Garamond', 'Palatino Linotype', serif;
    font-size: 1.15em !important;
    color: #3e2723;
    line-height: 1.5;
  }
  .reveal strong { color: #d84315; font-weight: 700; }
  .reveal em { color: #5d4037; font-style: italic; }
  
  /* Custom Blockquote */
  .reveal blockquote { 
    background-color: rgba(255, 255, 255, 0.6); 
    border-left: 5px solid #d84315; 
    padding: 20px !important; 
    box-shadow: 2px 2px 10px rgba(0,0,0,0.1);
    font-style: italic;
    width: 95% !important;
  }

  /* Utilities */
  .box-shadow { box-shadow: 0 4px 8px rgba(0,0,0,0.15); border-radius: 8px; }
  .split { display: flex; gap: 30px; align-items: center; justify-content: center; }
  .col { flex: 1; }
  .img-container { width: 100%; height: 300px; overflow: hidden; border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
  .img-cover { width: 100%; height: 100%; object-fit: cover; }
---

<!-- Title Slide -->
<section data-background-gradient="linear-gradient(to bottom, #fdfbf7, #ece9e6)">

# L'Ère de la Décision Statistique
### De l'infobésité à la stratégie concurrentielle

<br>
<hr style="width: 40%; border: 1px solid #8b4513; opacity: 0.5;">
<br>

**Présenté par :** Dieu Huong Doan
<br>
*Projet Universitaire - Licence 3*

</section>

---

## 1. Le Paradoxe des Données

<div class="split">
<div class="col" style="text-align: left;">

Nous faisons face à une explosion documentaire sans précédent.

*  **Le Volume :** 175 Zettaoctets de données prévus pour 2025.
*  **Le Risque :** L'infobésité (*Information Overload*).
*  **La Réalité :** Les entreprises sont riches en données mais pauvres en connaissances actionnables.

</div>
<div class="col">
  <!-- Image placeholder from Unsplash -->
  <div class="img-container">
    <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80" class="img-cover">
  </div>
  <p style="font-size: 0.8em !important; text-align: center; margin-top: 10px;"><em>"Avoir des données ne signifie pas avoir des réponses."</em></p>
</div>
</div>

---

## 2. Notre Solution Stratégique

Pour gravir la pyramide de la valeur, nous proposons une approche structurée :

<br>

1.   **Transformation Culturelle :**
    * Passer de l'intuition du dirigeant (*HiPPO*) à la preuve factuelle (*Data-Driven*).
2.   **Cadre Théorique :**
    * Appliquer le modèle **DIKW** (Data $\to$ Information $\to$ Knowledge $\to$ Wisdom).
3.   **Levier Méthodologique :**
    * Utiliser l'**économétrie** pour réduire l'incertitude.

---

<!-- History Slide - Grid Layout -->
## 3. Les Piliers de l'Économétrie

*Sur les épaules des géants*

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px; font-size: 0.85em; margin-top: 30px;">

<div style="background: rgba(255,255,255,0.7); padding: 15px; border-radius: 6px; border-left: 4px solid #3e2723;" class="box-shadow">
<strong>Ragnar Frisch (Nobel 1969)</strong><br>
Le père fondateur. Il invente le terme "Économétrie" et scelle l'union entre Théorie, Maths et Stats.
</div>

<div style="background: rgba(255,255,255,0.7); padding: 15px; border-radius: 6px; border-left: 4px solid #5d4037;" class="box-shadow">
<strong>Irving Fisher</strong><br>
Premier président de l'Econometric Society. Il formalise les indices économiques et la théorie monétaire.
</div>

<div style="background: rgba(255,255,255,0.7); padding: 15px; border-radius: 6px; border-left: 4px solid #8d6e63;" class="box-shadow">
<strong>Alfred Cowles</strong><br>
Mécène et fondateur de la <em>Cowles Commission</em>. Il finance et structure la recherche sur la causalité.
</div>

<div style="background: rgba(255,255,255,0.7); padding: 15px; border-radius: 6px; border-left: 4px solid #a1887f;" class="box-shadow">
<strong>Lawrence Klein (Nobel 1980)</strong><br>
Il rend l'économétrie opérationnelle pour la politique publique via la modélisation macroéconomique.
</div>

</div>

---

## 4. La Boîte à Outils (Typologie)

Pour analyser correctement, il faut d'abord structurer la donnée :

* **Cross-Section (Données en coupe) :**
    * Une photographie instantanée à un moment T (Comparaison spatiale).
*  **Time Series (Séries Temporelles) :**
    * Le film de l'évolution (Tendances et cycles).
*  **Panel Data (Données de Panel) :**
    * La combinaison des deux. C'est la méthode reine pour contrôler l'hétérogénéité individuelle.

---

## Le Modèle MCO
*Le cœur du réacteur*

$$Y_i = \alpha + \beta X_i + \epsilon_i$$

<div class="split" style="margin-top: 40px;">
<div class="col" style="text-align: left;">

* **$\alpha, \beta$ (Partie Déterministe) :**
    Ce que la théorie économique nous dit.
* **$\epsilon$ (Partie Stochastique) :**
    L'élément fondamental qui capture l'erreur de mesure et la liberté humaine.

</div>
<div class="col">
  <!-- Image placeholder -->
  ![[Formula Les données en coupe.jpg|450]]
</div>
</div>

---

### ⚠️Le Piège : Corrélation $\neq$ Causalité

> "Le chant du coq précède le soleil, mais ne le provoque pas."

<br>

* **Corrélation :** Deux courbes évoluent ensemble (Observation).
* **Causalité :** Un événement provoque l'autre (Mécanisme).
* **L'outil :** L'économétrie permet de tester la causalité *Ceteris Paribus* (toutes choses égales par ailleurs) pour éviter les conclusions hâtives (*Spurious Correlations*).

---

## 5. Études de Cas : La Transformation

<div class="split">

<div class="col" style="background: #fffaf0; padding: 25px; border-radius: 8px; border-top: 5px solid #ff9800; height: 100%;" class="box-shadow">
<h4 style="margin-top:0;">📦 Amazon</h4>
<em>Anticipatory Shipping</em>
<hr>
Grâce aux modèles prédictifs, Amazon n'attend plus la commande. L'algorithme pré-expédie le produit vers l'entrepôt local avant le clic.
</div>
</div>

---

## 6. Les Défis Éthiques

*La puissance de calcul implique des responsabilités*

1.   **GIGO (*Garbage In, Garbage Out*) :**
    * La qualité de l'analyse dépend strictement de la qualité des données d'entrée.
2.   **Biais Algorithmiques :**
    * Les modèles apprennent du passé et peuvent reproduire, voire amplifier, les discriminations humaines.
3.   **La Boîte Noire :**
    * Le compromis difficile entre performance (Deep Learning) et explicabilité.

---

<section data-background-gradient="linear-gradient(to top, #fdfbf7, #d7ccc8)">

## Conclusion

La transformation numérique a fait des statistiques le moteur de la stratégie.

Cependant, la donnée n'est que le carburant, pas le conducteur.

> **"L'économétrie est la boussole du stratège pour naviguer avec assurance dans le brouillard du Big Data."**

<br>
<br>

### Merci de votre attention.

</section>