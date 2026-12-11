# Passage du 11 décembre 2026
Base cumulative : 3f513c63c9ff4d75dcfcbbce4e231814c7e63df6, branche poi-sources du 4 décembre. Rapports du 31 octobre et du 4 décembre relus. Main vérifié : 47be31086bcbbf19391e8fdef9ce2416885a6ac4. HTML public consulté : knowledge 1.0.0 et intelligence 1.1.9 ; intent-v130 non référencé. Pas de test navigateur/téléphone.

Problème : pour Paris ou un lieu non reconnu, le moteur demandait simplement de quel lieu il s'agissait alors que la demande le nommait déjà. Correction de la clarification FR/IT/EN/ES : préciser qu'aucun lieu du catalogue n'a été identifié, inviter à fournir le nom complet ou une ville du Salento, donner Otranto comme exemple. Il ne s'agit pas d'une détection générale du hors-périmètre ; aucune affirmation que la destination n'existe pas. Le routage, la sélection et les données restent inchangés. Version proposée 1.1.14, URL préparée ; aucun déploiement.

Nouveau jeu : Paris et Atlantide dans les quatre langues, 8 contrôles execute avec catalogue réel et DOM minimal. Attentes : clarification mentionnant le catalogue, aucun POI attribué, aucun appel de création de parcours. Avant 0/8, après 8/8 : gain de formulation explicite, pas gain de reconnaissance géographique (l'abstention existait déjà). Source des attentes : absence dans poiData, index.html. Commande : node tests/weekly-abstention.cjs. Résultats avant/après conservés.

Régressions : lieux 50/50, réponses 8/8, thèmes 4/4, sources POI 4/4, intentions actives 18/18, module inactif 16/16. Syntaxe Node valide. Résultats datés joints. Aucun gain de latence ou coût annoncé, aucun LLM appelé.

Limites : questions isolées sans contexte précédent ; les changements de destination en cours de conversation restent à tester. Ce passage n'améliore pas la couverture du corpus ni la vérification externe des sources. Priorité suivante : tester Paris après Otranto pour contrôler les reprises abusives de contexte, puis les informations absentes pour un lieu reconnu.
