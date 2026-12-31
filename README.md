# !DAAT · Atelier continu · v0.5.0

[Ouvrir !DAAT v0.5.0 sur mobile ou ordinateur](https://samirneo.github.io/daat-preview/)

## Chat

Ouvrir **Chat** depuis la scène ou la barre des projets.

- Les commandes **Bilan du projet**, **Blocages**, **Prochaine tâche** et **Scène** lisent directement les données locales. Saisir le nom d’un disque pour retrouver ses voisins. Ces réponses sont calculées sans modèle.
- Pour discuter librement, choisir **Activer l’IA** et attendre que Qwen soit prêt. Le premier téléchargement depuis jsDelivr et Hugging Face représente environ 540 Mo. Préférer le Wi-Fi. Le navigateur peut réutiliser son cache. Aucun compte, abonnement ou jeton API requis.
- Essayer « Propose trois façons de débloquer mon projet ». Qwen reçoit un résumé du projet actif, jusqu’à quatre extraits de tâches et les derniers échanges libres. La génération se fait sur l’appareil. Les réponses peuvent être inexactes et ne modifient aucune tâche.
- **Arrêter** interrompt la génération et décharge le moteur. **Effacer** vide la conversation. Le chat reste en mémoire pendant la session et ne figure pas dans les exports.
- Si le téléchargement échoue ou si l’appareil manque de mémoire, les commandes restent disponibles. La vitesse dépend du processeur.

## Scène animée

L’arbre s’ouvre sans compte. Dix disques bicolores se séparent et se recomposent au fil des échanges sur 22 chemins. Les ondes et le journal retracent ces échanges. Le pourcentage indique la progression d’une simulation de 37 secondes qui se renouvelle avec des messages variables. Il peut reculer lorsqu’un test échoue.

- **Pause** fige la scène. **Animer** la relance. Si la réduction des animations est activée sur l’appareil, choisir **Animer** pour démarrer.
- **Impulsion** envoie un signal aléatoire. Pour choisir son trajet, sélectionner un disque puis une destination proposée. Une impulsion relance la scène en pause.
- Sur téléphone, **Flux** agrandit la chronologie et le journal. **Arbre** rétablit la vue d’ensemble.

## !DAAT / Projets

Le bouton **!DAAT / Projets** en bas de l’écran ouvre un espace de travail indépendant. On peut y organiser un projet en dix étapes, de l’intention à la diffusion. L’exemple modifiable « Les voix de Babel » permet de découvrir les commandes.

- Dans **Projets**, choisir **＋ Projet** puis ajouter des tâches. Une tâche contient un titre, une étape, un état et des notes. Toucher sa ligne pour la modifier ou la supprimer.
- Choisir une sphère pour filtrer les tâches par étape. Fermer le filtre ou choisir **Toutes** pour revenir au projet. Sur téléphone, les onglets **Arbre** et **Tâches** partagent la sélection.
- Orange indique un blocage, bleu une tâche en cours, gris une tâche à faire et vert une étape terminée. Une étape vide n’a pas de pastille. Les états sont prioritaires dans cet ordre. Le pourcentage compte les tâches terminées sur le projet entier. Les particules sur les 22 chemins sont décoratives.
- **Retour à l’arbre** reprend la simulation. La simulation reste indépendante du projet.

## Données

Sauvegarde automatique dans le stockage local du navigateur. Les données sont propres au site et au profil, accessibles aux scripts de la même origine. Éviter les secrets. **Projets → Exporter** télécharge le projet actif en JSON. Importer le fichier sur l’autre appareil crée une copie indépendante. Exporter avant d’effacer les données du navigateur. Utiliser un seul onglet pour les modifications.
