# Penny â€” canal de publication public

Ce depot ne contient **aucun code source** : il sert uniquement de **canal de mise a jour**
pour l'application Android Penny (le code source reste dans un depot prive).

## Contenu

| Fichier | Role |
|---|---|
| `release/latest.json` | Manifeste lu par l'application (version, empreintes SHA-256, notes, URL des APK et du moteur) |
| `release/*.apk.sha256` | Empreintes SHA-256 des APK publies |
| `release/engine-23.zip.sha256` | Empreinte du bundle moteur (mise a jour OTA sans reinstaller l'APK) |
| Releases GitHub (`v1.1.0`, ...) | APK arm64-v8a, APK armeabi-v7a (32 bits) et bundle moteur `engine-<n>.zip` |

## Manifeste

`https://raw.githubusercontent.com/christianpeter-lab/penny-releases/main/release/latest.json`

Aucun compte, aucun jeton, aucune telemetrie : l'application fait un simple GET HTTPS
anonyme de ce fichier JSON statique au lancement (et quand on appuie sur
Â« Verifier les mises a jour Â» dans l'ecran A propos).

## Installation

Telechargez l'APK correspondant a votre telephone depuis la derniere Release, verifiez
son empreinte SHA-256 (affichee dans Penny et publiee ici), puis installez-le par-dessus
l'ancienne version : vos medias, votre liaison WhatsApp et votre Code PIN sont conserves.