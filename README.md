# YumeBrick 🧱

Suivi de construction LEGO pour Yaoro : note la page / l'étape où tu t'es arrêté, et reprends exactement là, même des semaines plus tard.

**Site : https://mikey1234552525.github.io/yumebrick/**

## Fonctionnalités

- Onglets **En cours / Terminés / Wishlist / Stats**
- Ajout d'un set : nom, numéro, thème, nombre de pièces, photo (fichier, URL, ou photo officielle retrouvée par le numéro de set)
- Progression par set : page / étape actuelle et totale, boutons **+1 / −1** en un toucher, saisie directe, barre de progression en %
- Note de reprise (« je me suis arrêté ici parce que… ») et date de dernière session automatique
- Bandeau « Reprendre » : le set touché le plus récemment, en premier
- Fiche détail, recherche, filtre par thème, tri (repris récemment, nom, avancement, pièces)
- Stats : sets en cours / terminés, pièces totales, pages restantes, sets par thème, plus gros sets, avancement global
- Export / import JSON
- PWA installable, données en localStorage (démarrage vide)

## Limites

- Données locales à l'appareil (pas de synchro pour l'instant) : pense à exporter en JSON pour sauvegarder ou changer d'appareil.
- La photo automatique utilise le numéro de set (images Brickset / Rebrickable) ; sans numéro, seule une recherche web explicite est proposée.
