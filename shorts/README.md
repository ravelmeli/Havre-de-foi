# Havre de Foi : méthode de production des Shorts

## Règle de sujets
- À chaque demande de « sujet suivant », proposer **2 sujets : un de jour (prière du matin) et un de nuit (prière du soir)**.
- Les prières du soir (ex. « Famille protégée ») ont mieux performé : privilégier famille, protection, paix.
- Titres avec « ce matin » / « ce soir ». Publier le matin vers 6 h–7 h et le soir vers 19 h–20 h.

## Format
- 1080×1920, 30 fps, environ 70 à 85 s, un plan toutes les 2 à 5 s.
- Voix fournie par l'utilisateur (WAV), transcrite avec Whisper medium en français, alignée sur le script exact.
- Sous-titres 4 mots maximum, mots clés mis en valeur, versets en police à empattement avec la référence affichée.
- Sons : seulement une chimère discrète sur les références, deux clics et une clochette sur l'animation d'abonnement. Pas de son d'ouverture.
- Musique : `assets/music.mp3`, baisse sous la voix (ducking).
- Fonds : vidéos libres de Mixkit (720p).
- Versets cités d'après Louis Segond.

## Un projet par Short
Chaque dossier contient `index.html`, `compositions/`, `assets/` (voix, script, plans), `tools/` (génération), `thumbnail/` et `renders/` (non suivi par git).
