---
lang: fr
alt_url: /privacy-policy-en.html
title: "Politique de confidentialité"
description: "Politique de confidentialité de VDS Verify : cachets vérifiés sans être conservés sur nos serveurs, historique chiffré sur votre appareil, ni compte ni publicité."
---
# Politique de confidentialité de VDS Verify

_Date d'effet : 29/12/2026_

## 1. Qui sommes-nous ?

VDS Verify est une application de Stelau Conseil qui permet de lire, décoder et vérifier les Cachets Électroniques Visibles (CEV), dont les 2D-Doc. Stelau Conseil est responsable des traitements décrits dans cette page.

L'application fonctionne sans compte et ne contient ni publicité, ni outil de mesure d'audience ou de suivi ajouté par nos soins.

## 2. Données envoyées pour la vérification

Pour vérifier un cachet, l'application envoie à notre API :

- **le contenu du cachet**, qui peut comporter des données personnelles inscrites par l'émetteur du document (nom, adresse, date de naissance, portrait, etc.) ;
- **la version de l'application** et la plateforme utilisée (iOS ou Android) ;
- **une preuve d'intégrité**, décrite au point 3.

Le contenu du cachet est traité en mémoire, uniquement pour le décoder et contrôler sa signature. Il n'est ni enregistré sur nos serveurs, ni utilisé à d'autres fins. L'API est hébergée en France, chez Clever Cloud.

## 3. Preuve d'intégrité de l'application

Pour protéger notre API contre les usages abusifs, l'application joint à ses requêtes une preuve qu'elle est authentique. Cette preuve est produite avec **App Attest** (Apple) sur iOS et **Play Integrity** (Google) sur Android. Sur iOS, un identifiant de clé propre à l'installation est enregistré auprès de notre API. Il ne contient ni votre nom, ni le contenu des documents vérifiés.

Le contenu des cachets n'est pas transmis à Apple ou à Google dans ce cadre. Sur Android, une empreinte de la requête, qui ne permet pas d'en lire le contenu, est transmise à Google.

## 4. Données traitées sur votre appareil

- **Appareil photo, photos et fichiers** : les images et les PDF que vous scannez, importez ou partagez vers l'application sont analysés sur votre appareil. Ils ne sont pas envoyés à nos serveurs. Si vous partagez un lien vers un PDF, l'application télécharge ce fichier depuis le site concerné.
- **Texte du document** : le texte imprimé est lu sur votre appareil pour être comparé aux données du cachet. Il n'est ni envoyé à nos serveurs, ni conservé. Seule la liste des champs retrouvés ou non est jointe au résultat.
- **Biométrie** : l'authentification est assurée par votre système d'exploitation. L'application reçoit uniquement son résultat et n'accède à aucune donnée biométrique.

Sur Android, la lecture des codes et du texte utilise ML Kit, une bibliothèque de Google qui fonctionne sur l'appareil. Google peut recevoir des données techniques sur son fonctionnement, conformément à [sa documentation](https://developers.google.com/ml-kit/android-data-disclosure).

## 5. Historique sur votre appareil

Si l'historique est activé, les résultats des vérifications sont enregistrés sur votre appareil. L'historique est activé par défaut. Il est chiffré (AES-256), exclu des sauvegardes du système et n'est pas envoyé à nos serveurs.

Dans les paramètres, vous pouvez :

- désactiver l'historique, ce qui efface les résultats enregistrés ;
- protéger son accès par biométrie ;
- choisir une suppression automatique après 24 heures, 7, 30 ou 90 jours. Les résultats épinglés sont conservés. Sans ce réglage, les résultats restent sur l'appareil jusqu'à ce que vous les supprimiez.

Vous pouvez aussi supprimer un résultat ou tout l'historique depuis l'écran Historique.

## 6. Exports et partage

Les exports PDF et JSON contiennent les données du résultat et ne sont pas chiffrés. Ils ne sont transmis qu'aux destinataires et aux applications que vous choisissez. L'application supprime ensuite ses copies temporaires, mais ne contrôle pas celles que vous avez partagées ou enregistrées.

## 7. Site internet

Ce site n'utilise pas de cookie de suivi. Votre choix de thème, clair ou sombre, est enregistré dans votre navigateur. Le site est hébergé par GitHub Pages et utilise des polices Google Fonts : ces prestataires reçoivent votre adresse IP lorsque vous consultez une page, y compris depuis l'application (FAQ, conditions d'utilisation et politique de confidentialité).

Le site et l'application contiennent des liens vers des sites tiers, qui appliquent leurs propres politiques de confidentialité.

## 8. Vos droits

Vous disposez, dans les conditions prévues par le RGPD, de droits d'accès, de rectification, d'effacement, de limitation et d'opposition. Écrivez-nous à **privacy at stelau.com** pour les exercer. Nous ne pouvons pas consulter, corriger ou effacer à votre place l'historique de votre appareil : vous en avez seul la maîtrise.

Vous pouvez également adresser une réclamation à la [CNIL](https://www.cnil.fr/).

## 9. Modifications

Nous pouvons modifier cette politique, notamment lorsque l'application évolue. La version en vigueur est publiée sur cette page, avec sa date d'effet.

## 10. Contact

Pour toute question sur cette politique : **privacy at stelau.com**.
