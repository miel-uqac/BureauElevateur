# Table ajustable intelligente automatisée

Projet de stage visant à transformer une table ajustable manuelle en système motorisé intelligent contrôlé par microcontrôleur.


## Objectif

L’objectif de ce projet est de concevoir une table ajustable capable de modifier automatiquement sa hauteur, afin d’encourager de meilleures habitudes de travail (ex : alterner entre position assise et debout).

À terme, le système pourra fonctionner de manière autonome (ex : ajustement automatique après une certaine période).

## Fonctionnalités

- Contrôle de la montée et descente via boutons physiques
- Contrôle d’un actionneur linéaire 12V avec H-bridge
- Système de sécurité avec arrêt automatique
- Intégration de limit switches (fin de course)
- Logique empêchant les commandes conflictuelles (haut + bas en même temps)
- Base prête pour automatisation intelligente

##  Architecture du système

Le système repose sur les composants suivants :

- Microcontrôleur : Raspberry Pi Pico W
- Actionneur linéaire 12V
- H-bridge (contrôle direction moteur)
- Boutons physiques (entrée utilisateur)
- Limit switches (sécurité)



## Fonctionnement général

1. L’utilisateur appuie sur un bouton (haut ou bas)
2. Le microcontrôleur traite l’entrée
3. Le H-bridge alimente l’actionneur dans la bonne direction
4. Les limit switches arrêtent le mouvement en cas de fin de course
5. Le système bloque toute commande dangereuse


##  Résultats actuels

- Contrôle fonctionnel de l’actionneur via microcontrôleur
- Actionneur linéaire intégré sur la table
- Tests validés avec H-bridge
- Implémentation d’une logique sécuritaire fiable
- Code stable pour le contrôle manuel

Les prochaines étapes incluent :
- Intégration complète des composantes restantes sur la table
- Ajout des limit switches physiques
- Implémentation de fonctionnalités intelligentes (automatisation)


## Documentation complète

Pour plus de détails techniques (tests, branchements, code, étapes du projet) :

👉 [Voir le Wiki du projet](https://github.com/miel-uqac/BureauElevateur/wiki)


## Technologies utilisées

- MicroPython
- Raspberry Pi Pico W
- H-bridge
- Actionneur linéaire 12V
- Breadboard (prototype)

## Améliorations futures

- Ajustement automatique de la hauteur (ex : toutes les 30 minutes)
- Ajout d’une interface utilisateur (écran ou application)
- Intégration Wi-Fi pour contrôle à distance
- Optimisation du design et de l’intégration physique


## Auteur

**Thomas Tremblay**  
Étudiant en informatique à l'Université du Québec à Chicoutimi


## Contexte

Projet réalisé dans le cadre du cours *Stage-Projet (8INF309)*, visant à appliquer des concepts d’électronique, programmation embarquée et conception de systèmes.

---
