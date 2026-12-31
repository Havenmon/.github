# Contribuer

Le code de Havenmon est privé : ce guide s'adresse à l'équipe. Si tu es joueur, passe par le [Discord](https://discord.gg/havenmon).

## Le parcours d'un changement

1. **Une branche** à partir de `main`, avec le numéro de la tâche s'il y en a un : `proxy-12-file-d-attente`.
2. **De petits commits** en français, qui disent ce qui change pour celui qui lit : « File : garder la place deux minutes ».
3. **Une pull request** vers `main`, avec le même numéro au début du titre : `PROXY-12 : garder la place`.
4. **Les essais au vert**, puis **l'accord d'une autre personne**. Un nouvel envoi annule l'accord.
5. **La fusion.** La branche s'efface toute seule.

**Avant de fusionner, lis le README du dépôt** : pour plusieurs d'entre eux, fusionner dans `main` met en ligne.

## Les règles qui ne bougent pas

- Aucun secret dans git : ni mot de passe, ni jeton, ni clé, même dans un ancien commit. Un secret envoyé par erreur se remplace tout de suite ; l'effacer ne suffit pas.
- Ce qui part chez le joueur (launcher, mod) peut être ouvert par lui : rien de confidentiel dedans.
- Un choix qui change se note dans la documentation, dans la même pull request.

## Relire

Cherche d'abord ce qui peut casser pour un joueur, perdre une donnée ou ouvrir un accès. Le style vient après. Dis clairement ce qui bloque et ce qui n'est qu'une idée.
