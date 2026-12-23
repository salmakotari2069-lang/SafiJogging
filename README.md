# SafiJogging 🏃
Application Android (Kotlin) pour un club de course de safi. elle demande la permission de localisation avec EasyPermissions

## Fonctionnalités
- Demande la permission de localisation
- Affiche la position du coureur
- Indique « Zone sécurisée » ou « Hors zone »
- Propose de réessayer après un refus
- Ouvre les paramètres après deux refus

## Technologies
- Kotlin et XML (Empty Views Activity) 
- Android API 24 minimum
- EasyPermissions 3.0.0

## Permissions
- `ACCESS_FINE_LOCATION`
- `ACCESS_COARSE_LOCATION`

## Tests
1. Refuser une fois : « Réessayer ».
2. Refuser deux fois : « Ouvrir les paramètres ».
3. Autoriser (position précise) : « Suivi activé ✅ ».
4. Position à Safi : « Zone sécurisée ».
5. Position à Agadir : « Hors zone ».
