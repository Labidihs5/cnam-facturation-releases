# Récepteur CNAM : politique de confidentialité

*Dernière mise à jour : 25 décembre 2026*

Le Récepteur CNAM est un programme Windows qui reçoit sur le PC les lots de factures envoyés par l'application Android CNAM Facturation.

## Données traitées
- **Fichiers des lots** : factures, bordereaux et documents joints que l'utilisateur envoie depuis son téléphone. Ils peuvent contenir des données de patients (nom, numéro d'assuré, prise en charge).
- **Code d'appairage** : il est créé sur le PC et enregistré dans le dossier de l'application.
- **Journal de fonctionnement** : dates, noms des fichiers reçus et erreurs. Il est enregistré dans le dossier de l'application et ne dépasse pas 1 Mo.

## Où vont les données
- Les fichiers arrivent **uniquement par le réseau local** (Wi-Fi du même réseau) **ou par Bluetooth**, directement depuis le téléphone appairé.
- Ils sont enregistrés **sur le PC**, dans le dossier « Documents\CNAM Facturation » (ou dans le dossier choisi par l'utilisateur).
- Le Récepteur CNAM **n'envoie aucune donnée sur Internet**. Il ne contient ni publicité, ni statistiques d'utilisation, ni suivi.
- Aucune donnée n'est transmise à l'éditeur ni à un tiers.

## Sécurité
- Seul un téléphone qui connaît le code d'appairage peut envoyer des fichiers. Chaque demande est authentifiée (HMAC-SHA256), et le code ne circule jamais sur le réseau.
- Chaque fichier est vérifié (SHA-256) avant d'être enregistré. Seul le dossier de réception peut être écrit.

## Conservation et suppression
- Les fichiers reçus restent sur le PC tant que l'utilisateur ne les supprime pas.
- Si l'application a été installée depuis le Microsoft Store, sa désinstallation supprime le code d'appairage et le journal. Les lots reçus, rangés dans Documents, sont conservés.

## Contact
Pour toute question : **support.cnamfacturation@gmail.com**
