# Échecs en ligne

Jeu d'échecs en ligne, gratuit, sans compte et sans installation.

**Jouer : https://emmatchouya-source.github.io/echecs/**

1. Clique sur **Commencer** : ta partie apparaît chez tous les visiteurs de la page.
2. Une autre personne qui ouvre la page voit « … attend un adversaire » et clique sur **Accepter**.
3. La partie démarre, couleurs tirées au hasard. Tu peux aussi envoyer le lien de ta partie à quelqu'un.

Les coups passent directement d'un navigateur à l'autre (WebRTC via [PeerJS](https://peerjs.com)) ; aucune partie n'est stockée sur un serveur. Toutes les règles sont gérées : roque, prise en passant, promotion, échec et mat, pat, nulle par 50 coups, triple répétition et matériel insuffisant.

Tout le jeu tient dans `index.html`.
