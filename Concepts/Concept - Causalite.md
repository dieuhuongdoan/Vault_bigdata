<div style="background: linear-gradient(90deg, #56ab2f 0%, #a8e063 100%); padding: 20px; border-radius: 12px; margin-bottom: 20px; box-shadow: 0 8px 20px rgba(0,0,0,0.15); color: white;"> <h1 style="margin: 0; font-size: 1.8em; text-shadow: 0 2px 4px rgba(0,0,0,0.3);">🔗 Causalité vs Corrélation</h1> <p style="margin: 5px 0 0 0; font-style: italic; opacity: 0.9;">"Correlation does not imply causation."</p> </div>

<div style="padding: 20px; border: 1px solid #E0E0E0; border-radius: 10px; background: #FFFFFF; color: #333;">

<h3 style="color: #2E7D32; margin-top: 0; border-bottom: 2px solid #F0F0F0; padding-bottom: 5px;">Le Piège Classique</h3> <p style="text-align: justify;"> En analyse de données, une erreur fréquente est de confondre :</p> <ul> <li><strong>Corrélation :</strong> Deux variables évoluent ensemble (ex: Ventes de glaces et Noyades).</li> <li><strong>Causalité :</strong> Une variable <em>provoque</em> le changement de l'autre (ex: La chaleur augmente les ventes de glaces ET les baignades).</li> </ul>

<div style="margin-top: 20px; background: #F1F8E9; padding: 15px; border-radius: 8px; border-left: 4px solid #56ab2f;"> <h4 style="margin: 0 0 10px 0; color: #33691E;">🧪 Ceteris Paribus (Toutes choses égales par ailleurs)</h4> <p style="margin: 0;"> Pour prouver une causalité en économétrie, on doit raisonner <em>Ceteris Paribus</em>. On cherche à isoler l'effet pur de $X$ sur $Y$ en "gelant" toutes les autres variables influentes.</p> </div>

<h3 style="color: #2E7D32; margin-top: 20px; border-bottom: 2px solid #F0F0F0; padding-bottom: 5px;">Exemple Absurde</h3> <p>Il existe une corrélation statistique de 99% entre <em>"La consommation de fromage par habitant"</em> et <em>"Le nombre de personnes mortes étranglées par leurs draps"</em>.

👉 <strong>Conclusion Data-Driven erronée :</strong> Manger du fromage est dangereux au lit.

👉 <strong>Réalité :</strong> Pure coïncidence (Corrélation fallacieuse ou "Spurious Correlation").</p> </div>