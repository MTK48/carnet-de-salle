# Grind

Appli web installable pour organiser sa semaine de musculation : planning lu depuis un Google Sheet partagé par lien, séances composées exercice par exercice, suivi de séance avec minuteur de repos, progression en graphiques et suivi du corps (poids, masse grasse, IMC, FFMI).

Les données sont enregistrées dans le navigateur du téléphone. Deux façons de les sauvegarder, depuis Réglages :

- **Sauvegarde en ligne** (facultative) : une copie part dans ton Google Drive après chaque changement, via ton propre script Google (`sauvegarde-google/Code.gs`, à publier en application Web). Le script range un fichier courant et une copie par jour (30 jours) dans le dossier « Grind – sauvegardes », et refuse toute sauvegarde vide.
- **Sauvegarde fichier** : Exporter / Importer.

Publiée automatiquement sur GitHub Pages à chaque modification (voir `.github/workflows/publier.yml`).
