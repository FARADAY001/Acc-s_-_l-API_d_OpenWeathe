# Application Météo — Activité n°4 (Accès à l'API OpenWeather)

Application Flutter en architecture **MVC + Provider** consommant l'API [OpenWeather](https://openweathermap.org) pour afficher la météo actuelle d'une ville recherchée par l'utilisateur.

## Fonctionnalités

- Recherche de la météo actuelle par nom de ville
- Affichage : température, ressenti, min/max, humidité, pression, vent (vitesse + direction cardinale), visibilité, lever/coucher du soleil
- Dégradé de fond et emoji qui changent selon la météo (et selon jour/nuit)
- Historique des 5 dernières recherches, avec relance en un clic
- Gestion des états : chargement, succès, erreur (ville introuvable, clé API invalide, quota dépassé, pas de réseau...)
- Interface entièrement en français (dates, descriptions météo)

## Architecture

Le projet suit une architecture **MVC** complétée par une couche **Service** dédiée aux appels réseau, et une couche **Utils** pour les fonctions de formatage :

```
lib/
├── main.dart                     # Point d'entrée : initialisations + injection Provider
├── controllers/
│   └── weather_controller.dart   # Contrôleur (C) : gère l'état (ChangeNotifier) et l'historique
├── models/
│   └── weather_model.dart        # Modèle (M) : structure immuable des données météo (JSON -> objet)
├── views/
│   └── weather_view.dart         # Vue (V) : écran principal, écoute le Contrôleur via Consumer
├── widgets/
│   └── weather_widgets.dart      # Widgets réutilisables : barre de recherche, cartes, états initial/chargement/erreur
├── services/
│   ├── api_config.dart           # Configuration centralisée (clé API, URL de base)
│   ├── weather_service.dart      # Appel HTTP à l'API OpenWeather + gestion des codes de statut
│   └── weather_exceptions.dart   # Exceptions métier (ville introuvable, clé invalide, réseau...)
└── utils/
    └── weather_utils.dart        # Fonctions pures : couleurs, emoji, formatage date/heure/température
```

**Flux de données :** `Vue` → appelle `Contrôleur.fetchWeather()` → délègue à `WeatherService` → requête HTTP vers OpenWeather → parsing JSON dans `WeatherModel` → `Contrôleur` met à jour son état et notifie → `Vue` se redessine automatiquement (Provider/Consumer).

## Prérequis

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart >= 3.0.0)
- Un appareil/émulateur, ou un navigateur (le projet supporte Flutter Web)
- Une clé API [OpenWeather](https://openweathermap.org/api) (gratuite, section "API keys" après inscription)

## Installation

```bash
git clone <url-du-depot>
cd activite4
flutter pub get
```

### Configuration de la clé API

La clé API est centralisée dans [`lib/services/api_config.dart`](lib/services/api_config.dart). Remplacez la valeur de `apiKey` par votre propre clé obtenue sur OpenWeather :

```dart
static const String apiKey = 'VOTRE_CLE_API_ICI';
```

> Dans un projet réel, cette clé serait exclue du dépôt Git (`.gitignore`) plutôt que codée en dur ; ici elle est laissée visible à des fins pédagogiques.

## Lancer l'application

```bash
flutter run
```

Pour cibler une plateforme précise :

```bash
flutter run -d chrome     # Web
flutter run -d windows    # Windows desktop
```

## Dépendances principales

| Package | Rôle |
|---|---|
| [`provider`](https://pub.dev/packages/provider) | Gestion d'état (liaison Contrôleur ↔ Vue) |
| [`http`](https://pub.dev/packages/http) | Requêtes HTTP vers l'API OpenWeather |
| [`intl`](https://pub.dev/packages/intl) | Formatage des dates/heures en français |
| [`flutter_animate`](https://pub.dev/packages/flutter_animate) | Animations déclaratives de l'interface |

## Gestion des erreurs

Les erreurs de l'API sont traduites en exceptions métier dédiées (`lib/services/weather_exceptions.dart`), chacune portant un message déjà prêt à afficher :

| Code HTTP / cas | Exception | Message |
|---|---|---|
| 401 | `InvalidApiKeyException` | Clé API invalide |
| 404 | `CityNotFoundException` | Ville introuvable |
| 429 | `TooManyRequestsException` | Limite de requêtes atteinte |
| autre code | `ServerErrorException` | Erreur serveur |
| pas de réponse | `NetworkException` | Pas de connexion internet |

## Auteur

Projet réalisé dans le cadre de l'activité n°4 — Accès à une API REST avec Flutter.
