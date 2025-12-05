Village NIRD - Gestion Numérique Responsable
Ce fichier HTML (sujet2025.html) implémente l'interface web pour le Village NIRD (Numérique Responsable et Dépendance), un outil interactif visant à sensibiliser et à fournir des conseils pratiques pour la réduction des dépendances numériques dans divers domaines.

 Aperçu du Projet
L'application est divisée en deux pages principales :

Page d'accueil (Village NIRD) : Présente les domaines clés de la gestion numérique responsable (Logiciels, Matériel, Données, Formation) sous forme de cartes interactives.

Page de dépendances : Affiche des conseils spécifiques pour réduire les dépendances numériques dans huit catégories différentes (Logiciels, Matériel, Données, Énergie, Communication, Sécurité, Formation, Culture Numérique) et présente la progression via un graphique à barres.

🛠️ Technologies Utilisées
HTML5 : Structure de la page web.

CSS3 : Mise en page, styles modernes (thème sombre, dégradé animé, cartes floues avec backdrop-filter).

JavaScript (Vanilla JS) : Gestion des transitions de pages, affichage dynamique des conseils, animations de fond (particules) et des personnages.

Chart.js : Bibliothèque utilisée pour créer le graphique de progression des dépendances (#depChart).

jsPDF : Bibliothèque utilisée pour la fonctionnalité d'exportation des conseils en format PDF.

Icons8 : Source des icônes utilisées pour les domaines et les personnages.

Google Fonts (Poppins) : Police de caractères utilisée pour l'esthétique générale.

 Fonctionnalités Clés
Navigation Fluide : Transitions animées entre la page d'accueil et la page des dépendances.

Conseils Thématiques : Affichage des bonnes pratiques pour huit domaines de dépendance numérique.

Visualisation de la Progression : Graphique à barres animé montrant un niveau de "Progression Réduction Dépendances" pour chaque domaine (données statiques dans le code).

Interaction Utilisateur :

Boutons Copier les conseils : Utilise l'API navigator.clipboard pour copier la liste des conseils affichés.

Bouton Télécharger PDF : Utilise jsPDF pour générer et télécharger un document PDF contenant les conseils actuellement affichés.

Esthétique Moderne :

Fond animé avec des particules sur un dégradé.

Animation de personnages en bas de la page d'accueil.

Effets de survol (hover) sur les cartes et les boutons.

Structure du Code
Le code JavaScript est structuré pour gérer :

goToPage1() / goToPage2() : Fonctions pour gérer les transitions de pages.

missions Object : Contient les données des huit domaines, incluant la liste des conseils (tips) et un pourcentage de progression statique (progress).

depChart : Initialisation et animation du graphique Chart.js.

showDependencyTips(type) : Gère l'affichage des conseils spécifiques au domaine sélectionné avec une animation d'apparition.

copyTips() / downloadPDF() : Implémentent les fonctions d'exportation.

Animations : Fonctions pour l'animation du fond (animate()) et des personnages (animateCharacters()).

 Exécution
Pour visualiser le Village NIRD :

Ouvrez le fichier sujet2025.html directement dans un navigateur web moderne (Chrome, Firefox, Edge, etc.).
