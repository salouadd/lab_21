# Sensor Lab - Exploitation des Capteurs Android

## 📱 À propos du projet
Ce projet est une application Android complète conçue pour explorer et exploiter les capacités des capteurs embarqués dans un smartphone. Elle permet de lister les capteurs disponibles, de visualiser leurs caractéristiques techniques, de suivre les mesures en temps réel via des graphiques dynamiques et d'implémenter une logique intelligente de reconnaissance d'activité.

## 🚀 Fonctionnalités
L'application est organisée via un menu latéral (Navigation Drawer) offrant les modules suivants :

1.  **Liste des Capteurs** : Affiche tous les capteurs présents sur l'appareil avec leurs détails (Vendeur, Résolution, Consommation, Portée maximale, etc.).
2.  **Graphiques en Temps Réel** : Visualisation de l'évolution des données pour :
    *   La température ambiante.
    *   L'humidité relative.
    *   Le capteur de proximité (détection d'objets proches).
    *   Le champ magnétique (calcul de la norme Magnitude).
3.  **Capteurs de Mouvement** : Suivi précis de l'Accéléromètre (axes x, y, z), de la Gravité et du Gyroscope (rad/s).
4.  **Compteur de Pas** : Mesure du nombre de pas depuis le démarrage et durant la session actuelle, avec une gestion optimisée de l'énergie.
5.  **Boussole Numérique** : Détermination de l'orientation du téléphone (Nord, Sud, Est, Ouest) en combinant l'accéléromètre et le magnétomètre.
6.  **Reconnaissance d'Activité** : Utilisation d'un filtre passe-bas et d'analyses statistiques (écart-type, moyenne) pour détecter si l'utilisateur marche, saute ou est immobile.

## 🏗️ Structure du Projet
Le projet suit une architecture modulaire pour une meilleure maintenabilité :

*   **`fragments/`** : Contient les différents écrans de l'application (un fragment par type de capteur).
*   **`views/`** : Inclut la classe `LineChartView.java`, un composant graphique personnalisé dessiné sur `Canvas` (sans bibliothèque externe).
*   **`utils/`** : Classes utilitaires comme `SensorFormatter` pour le formatage des données techniques.
*   **`MainActivity`** : Point d'entrée gérant la navigation et le cycle de vie des capteurs.

## 🛠️ Détails Techniques
*   **Langages** : Java / Kotlin.
*   **Interface** : XML avec `ViewBinding` et `Material Components`.
*   **Gestion des Capteurs** : Utilisation intensive de `SensorManager` et `SensorEventListener`.
*   **Traitement du Signal** : Implémentation d'un filtre passe-bas pour isoler la gravité du mouvement linéaire dans le module de reconnaissance d'activité.

## 📦 Installation
1. Clonez le dépôt.
2. Ouvrez le projet dans **Android Studio**.
3. Assurez-vous que le projet est synchronisé avec Gradle.
4. Lancez l'application sur un appareil physique pour une expérience optimale (certains capteurs comme le compteur de pas ne sont pas disponibles sur émulateur).

## 📝 Permissions
L'application nécessite la permission suivante :
*   `android.permission.ACTIVITY_RECOGNITION` : Pour le fonctionnement du compteur de pas sur les versions récentes d'Android.
