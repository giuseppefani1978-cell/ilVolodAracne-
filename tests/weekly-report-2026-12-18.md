# Passage du 18 décembre 2026
Base cumulative : 44b4c910237ff21f6e65d03da2746d32edd42d95 (branche du 11 décembre). Fichiers récupérés via GitHub après échec TLS du clone. Aucun AGENTS.md dans l'arbre. Rapport précédent et code consultés. HTML public : knowledge 1.0.0, intelligence 1.1.9 ; intent-v130 non référencé. Vérification HTTP uniquement.

Erreur reproduite dans quatre langues : après une présentation d'Otranto, demander l'histoire de Paris renvoie l'histoire d'Otranto (1480 et ses sources). Le repli territorial considérait toute question historique comme une continuation. Correction ciblée : une formulation histoire de / storia di / history of ou about / historia de n'autorise plus à elle seule la reprise implicite du dernier territoire. Les lieux reconnus continuent à être résolus normalement. Version proposée 1.1.15, aucun déploiement.

Test séquentiel execute FR/IT/EN/ES, catalogue et corpus réels, DOM simulé : avant 0/4, après 4/4. Attente : ne pas restituer le fait 1480 ou les références italia.it d'Otranto pour Paris. Résultats context-before/after-2026-12-18.json. Commande : node tests/weekly-context-switch.cjs. Ce contrôle est ciblé, pas une preuve générale d'abstention géographique.

Régressions exécutées : lieux 50/50 ; réponses 8/8 ; thèmes 4/4 ; POI 4/4 ; abstention isolée 8/8 ; intentions actives 18/18 ; module inactif 16/16. Aucun test téléphone, coût ou gain de latence revendiqué. Aucun appel LLM.

Limites : règle lexicale restreinte aux formulations historiques testées. Les autres aspects et reformulations ainsi que les reprises pronominales nécessitent un jeu séquentiel plus large. Les sources externes n'ont pas été revérifiées. Priorité suivante : étendre les séquences aux questions nature, autour et informations absentes sans perdre les continuations légitimes.
