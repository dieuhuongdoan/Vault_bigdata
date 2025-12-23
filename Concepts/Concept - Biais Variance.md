<div style="background: linear-gradient(90deg, #EB3349 0%, #F45C43 100%); padding: 20px; border-radius: 12px; margin-bottom: 20px; box-shadow: 0 8px 20px rgba(0,0,0,0.15); color: white;"> <h1 style="margin: 0; font-size: 1.8em; text-shadow: 0 2px 4px rgba(0,0,0,0.3);">⚖️ Compromis Biais vs Variance</h1> <p style="margin: 5px 0 0 0; font-style: italic; opacity: 0.9;">Le dilemme fondamental du Machine Learning.</p> </div>

<div style="padding: 20px; border: 1px solid #E0E0E0; border-radius: 10px; background: #FFFFFF; color: #333;">

<h3 style="color: #C62828; margin-top: 0; border-bottom: 2px solid #F0F0F0; padding-bottom: 5px;">Définition</h3> <p style="text-align: justify;"> Tout modèle prédictif souffre de deux types d'erreurs principales. L'objectif est de trouver le point d'équilibre optimal (Sweet Spot) entre les deux.</p>

<div style="display: flex; gap: 15px; margin-top: 20px;">

<div style="flex: 1; background: #FFEBEE; padding: 15px; border-radius: 8px; border: 1px solid #FFCDD2;"> <strong style="color: #B71C1C;">Biais (Bias)</strong> <p style="font-size: 0.9em; margin-top: 5px;">Le <strong>biais </strong>mesure l’<strong>erreur systématique</strong> introduite par un modèle trop simple ou mal spécifié. Il correspond à l’écart moyen entre la prédiction du modèle et la vraie valeur du phénomène étudié.</p> <ul style="font-size: 0.85em; padding-left: 15px; margin-bottom: 0;"> </li> <li><strong>Risque :</strong> Un biais élevé signifie que le modèle ne capture pas la structure réelle des données, ce qui conduit au sous-apprentissage (underfitting).</li> </ul> </div>


<div style="flex: 1; background: #E3F2FD; padding: 15px; border-radius: 8px; border: 1px solid #BBDEFB;"> <strong style="color: #0D47A1;">Variance</strong> <p style="font-size: 0.9em; margin-top: 5px;">La <strong>variance</strong> mesure la sensibilité du modèle aux fluctuations de l’échantillon d’apprentissage.  Elle indique à quel point les prédictions du modèle varient lorsque l’on change légèrement les données d’entraînement.</p> <ul style="font-size: 0.85em; padding-left: 15px; margin-bottom: 0;"> <li><strong>Symptôme :</strong> Le modèle est dispersé, il change radicalement si on change un peu les données.</li> <li><strong>Risque :</strong> Une variance élevée signifie que le modèle est trop complexe, ce qui conduit au sur-apprentissage (overfitting).</li> </ul> </div>

</div>

<h3 style="color: #C62828; margin-top: 20px; border-bottom: 2px solid #F0F0F0; padding-bottom: 5px;">Analogie de la Cible</h3> <ul style="list-style-type: none; padding: 0;"> <li>🎯 <strong>Faible Biais, Faible Variance :</strong> Tous les tirs sont au centre (Idéal).</li> <li>❌ <strong>Fort Biais, Faible Variance :</strong> Tous les tirs sont groupés, mais à côté de la cible.</li> <li>❌ <strong>Faible Biais, Forte Variance :</strong> Les tirs sont autour du centre, mais très éparpillés.</li> </ul> </div>