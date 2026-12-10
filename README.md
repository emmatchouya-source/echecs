# Échecs en ligne

Jeu d'échecs en ligne, gratuit, sans compte et sans installation : l'échiquier et un bouton **Commencer**.

**Jouer : https://emmatchouya-source.github.io/echecs/**

- Clique sur **Commencer**. Si quelqu'un attend déjà, la partie démarre avec lui ; sinon tu attends, et la prochaine personne qui ouvre la page et clique sur Commencer te rejoint.
- Ton nom est sous l'échiquier et se modifie à tout moment, même pendant la partie.
- Si tu quittes la page, la partie reprend exactement où elle en était à ton retour. Seules la partie en cours et les deux précédentes sont gardées.

Les coups passent directement d'un navigateur à l'autre (WebRTC via [PeerJS](https://peerjs.com)) ; aucune partie n'est stockée sur un serveur. Toutes les règles sont gérées : roque, prise en passant, promotion, échec et mat, pat, nulle par 50 coups, triple répétition et matériel insuffisant.
