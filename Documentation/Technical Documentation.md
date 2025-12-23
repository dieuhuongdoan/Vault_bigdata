---
tags:
  - documentation
  - reflexivity
  - technical
author: Dieu Huong Doan
created: 2025-11-20
status: final
---
<div style="background: linear-gradient(90deg, #1A376F 0%, #A5B8D8 100%); padding: 32px; border-radius: 16px; margin-bottom: 28px; box-shadow: 0 18px 40px rgba(0,0,0,0.18); position: relative; overflow: hidden; color:#FFFFFF;"> <div style="position:absolute; inset:-30%; background: radial-gradient(60% 60% at 85% 25%, rgba(255,255,255,0.22), transparent 60%); filter: blur(40px);"></div> <h1 style="margin: 0; font-size: 2.35em; line-height: 1.15; letter-spacing: .2px; text-shadow: 0 3px 10px rgba(0,0,0,0.35); color:#FFFFFF;">📘 Documentation Technique</h1> <p style="margin: 10px 0 0 0; font-style: italic; opacity: .95; color:#FFFFFF;">Rapport de réflexivité sur la conception et la structure du Vault.</p>

<!-- Navigation Menu -->

<div style="margin-top:16px; display:flex; gap:10px; flex-wrap:wrap;"> <a href="../HOMEPAGE.md" class="internal-link" style="text-decoration:none; padding:10px 14px; border-radius:12px; background: rgba(255,255,255,0.16); color:#00FFFF; border:1px solid rgba(255,255,255,0.36); font-weight:700; letter-spacing:.2px; box-shadow: 0 6px 18px rgba(0,0,0,0.18);">🏠 Retour au Dashboard</a> </div> </div>

<main class="wrap">

<div id="design" style="padding: 22px; border: 1px solid #D0D9E8; border-radius: 14px; box-shadow: 0 14px 30px rgba(0,0,0,0.06); background: #FFFFFF; color:#2A2A2A; margin-bottom: 22px;"> <h2 style="font-size: 1.7em; color: #1A376F; border-bottom: 2px solid #E6EAF2; padding-bottom: 8px; margin-top: 0; letter-spacing: 0.3px;">1. Choix du Thème et Esthétique</h2> <h3 style="font-size: 1.2em; color: #1A376F; margin-top: 15px;">🎨 Concept Visuel</h3> <p style="font-size: 1.05em; color: #333;">Pour ce projet, j'ai opté pour une identité visuelle <strong>"Corporate Tech"</strong> utilisant une palette de dégradés bleus (<code>#1A376F</code> à <code>#A5B8D8</code>). Ce choix n'est pas anodin : le bleu évoque la confiance, la technologie et la rigueur statistique, s'alignant parfaitement avec le sujet de la transformation numérique.</p>

<h3 style="font-size: 1.2em; color: #1A376F; margin-top: 15px;">🖌️ Personnalisation CSS</h3> <p style="font-size: 1.05em; color: #333;">Afin de dépasser les limites du Markdown standard, j'ai intégré des composants HTML/CSS "inline" (comme celui que vous voyez actuellement) pour structurer l'information :</p> <ul style="padding-left: 20px; color: #333;"> <li><strong>Headers Gradient :</strong> Créent une hiérarchie visuelle forte et une identité unique.</li> <li><strong>Cartes de Navigation :</strong> Améliorent l'expérience utilisateur (UX) en facilitant la circulation entre les notes.</li> <li><strong>Callouts (Admonitions) :</strong> Utilisés pour mettre en exergue les définitions clés.</li> </ul> </div>

<div id="structure" style="padding: 22px; border: 1px solid #D0D9E8; border-radius: 14px; box-shadow: 0 14px 30px rgba(0,0,0,0.06); background: #FFFFFF; color:#2A2A2A; margin-bottom: 22px;"> <h2 style="font-size: 1.7em; color: #1A376F; border-bottom: 2px solid #E6EAF2; padding-bottom: 8px; margin-top: 0; letter-spacing: 0.3px;">2. Organisation et Structure</h2> <p style="font-size: 1.05em; color: #333;">La structure du Vault suit la méthodologie <strong>MOC (Map of Content)</strong>, centralisée autour du fichier <code>HOMEPAGE.md</code>. Cette approche garantit que tout contenu est accessible en moins de deux clics.</p>

<div style="background: #F4F7FB; padding: 15px; border-radius: 8px; border-left: 4px solid #1A376F;"> <h4 style="margin-top:0; color: #1A376F;">📂 Arborescence des Dossiers</h4> <ul> <li><strong><code>La transformation numérique/</code> :</strong> Contient les "notes atomiques" (les chapitres).</li> <li><strong><code>Data/</code> :</strong> Héberge les données brutes (ex: <code>Data_Scraping_Table.md</code>).</li> <li><strong><code>pdf_file/</code> (Archives & Cas d'Étude) :</strong> Stocke les documents externes (_Policy Brief_, _Dossier Annecy_).

<em>Justification : Ces fichiers servent de <strong>corpus documentaire</strong> pour illustrer les concepts théoriques (ex: l'analyse prescriptive au Chapitre 3).</em></li> </ul> </div> </div>

<div id="tech" style="padding: 22px; border: 1px solid #D0D9E8; border-radius: 14px; box-shadow: 0 14px 30px rgba(0,0,0,0.06); background: #FFFFFF; color:#2A2A2A; margin-bottom: 22px;"> <h2 style="font-size: 1.7em; color: #1A376F; border-bottom: 2px solid #E6EAF2; padding-bottom: 8px; margin-top: 0; letter-spacing: 0.3px;">3. Usage des Techniques Avancées</h2>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 15px;"> <div style="background: #F4F7FB; border: 1px solid #D0D9E8; border-radius: 12px; padding: 15px;"> <h4 style="color: #1A376F; margin-top:0;">🔌 Dataview</h4> <p style="font-size: 0.9em;">Utilisé dans <code>HOMEPAGE.md</code> pour le sommaire dynamique et dans <code>Data_Scraping_Table.md</code> pour les requêtes SQL-like.</p> </div> <div style="background: #F4F7FB; border: 1px solid #D0D9E8; border-radius: 12px; padding: 15px;"> <h4 style="color: #1A376F; margin-top:0;">🗺️ Canvas</h4> <p style="font-size: 0.9em;">Le fichier <code>Project_Canvas.canvas</code> offre une vue systémique, reliant la théorie (DIKW) aux risques (Éthique).</p> </div> </div> </div>

<div id="reflexivity" style="padding: 22px; border: 1px solid #D0D9E8; border-radius: 14px; box-shadow: 0 14px 30px rgba(0,0,0,0.06); background: #FFFFFF; color:#2A2A2A; margin-bottom: 22px;"> <h2 style="font-size: 1.7em; color: #1A376F; border-bottom: 2px solid #E6EAF2; padding-bottom: 8px; margin-top: 0; letter-spacing: 0.3px;">4. Réflexivité (Auto-évaluation)</h2> <p style="font-size: 1.05em; color: #333;">La réalisation de ce Vault m'a permis de mettre en pratique le concept de <strong>"Literate Programming"</strong> appliqué à la gestion des connaissances : le code (HTML/Dataview) et le texte narratif coexistent pour créer un document vivant.</p> <p style="font-size: 1.05em; color: #333;">La principale difficulté a été de maintenir un équilibre entre l'esthétique (HTML) et la lisibilité du code source (Markdown). Pour des projets futurs, l'externalisation du CSS dans des "Snippets" serait une amélioration pertinente.</p> </div>

</main>

<div style="text-align:center; font-size: 0.8em; opacity: 0.7; margin-top: 40px;"> <p>Documentation Technique · Projet Vault L3</p> </div>