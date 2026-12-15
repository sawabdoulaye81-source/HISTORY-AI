[gemini-code-1797356508515.md](https://github.com/user-attachments/files/36395552/gemini-code-1797356508515.md)
# Histoire AI

Application web dédiée à l'exploration historique par pays et par thème, combinant des recherches Wikipédia, des vidéos YouTube, un sélecteur de pays dynamique et un affichage clair des erreurs avec leur code.

## Fonctionnalités

* **Choix du pays :** sélectionne ton pays actuel ou saisis un autre pays pour adapter automatiquement les recherches et libellés historiques.
* **Exploration thématique :** accès rapide aux grands thèmes historiques (Première Guerre mondiale, Seconde Guerre mondiale, Révolution française, personnalités historiques et histoire du pays choisi).
* **Sources intégrées :** consultation d'articles Wikipédia et de vidéos YouTube liées à ta recherche.
* **Gestion des erreurs :** affichage explicite des problèmes rencontrés avec leur numéro/code d'erreur.
* **Clé YouTube :** prise en charge d'une clé YouTube partagée avec possibilité de renseigner ou remplacer une clé personnelle dans les paramètres.

## Structure du projet

* `index.html` : interface complète et logique de l'application Histoire AI.
* `README.md` : documentation du dépôt.

## Déploiement sur GitHub Pages

1. Place `index.html` à la racine du dépôt `HISTORY-AI`.
2. Ouvre **Settings** > **Pages** dans le dépôt.
3. Choisis la branche `main` et le dossier `/ (root)`, puis clique sur **Save**.
4. Une fois la publication terminée, l'application sera accessible à l'adresse :
   `https://sawabdoulaye81-source.github.io/HISTORY-AI/`

## Sécurité et clé API

* Évite de laisser une clé API secrète en clair dans un dépôt public.
* Si tu utilises une clé YouTube commune, configure les restrictions adaptées dans Google Cloud ou passe par un relais côté serveur.
