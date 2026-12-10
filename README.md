# Échecs en ligne

Jeu d'échecs en ligne, gratuit, sans compte et sans installation.

**Jouer : https://emmatchouya-source.github.io/echecs/**

- Une seule salle partagée par tous les visiteurs de la page.
- **Commencer** : ta proposition de partie s'affiche chez tout le monde. **Le premier qui clique sur « Accepter le défi » joue.**
- Pendant une partie, les autres **la regardent en direct** et peuvent **rejoindre la file d'attente** en entrant leur nom.
- À la fin d'une partie, le gagnant affronte le premier de la file (sur une nulle, les deux premiers de la file jouent).
- Quitter la page ne perd rien : la partie est gardée et reprend à ton retour. Un joueur qui ne joue pas pendant 10 minutes perd au temps.

Fonctionnement : l'état de la salle passe par un broker MQTT public (`broker.emqx.io`, en WebSocket sécurisé) et y reste mémorisé ; chaque navigateur vérifie tous les coups avec les règles des échecs (roque, prise en passant, promotion, mat, pat, nulles).
