---
title: Politique de confidentialite - KipitHome
---

# Politique de confidentialité de KipitHome

**Dernière mise à jour : 15 octobre 2026**
**Éditeur : Youkar.** Contact : YoukarC@hotmail.com

> Ce texte décrit ce que fait l'application. Ce n'est pas un avis juridique.
>
> Également disponible en [English](en/) · [Nederlands](nl/).

## En une phrase

KipitHome est un carnet de maison entièrement hors ligne, sur Android comme sur
iPhone et iPad. L'application n'a **aucun serveur**, **aucun compte**, et
n'envoie rien d'elle-même : ce que vous y notez ne quitte votre appareil que
si **vous** le faites sortir (export, partage, sauvegarde de l'appareil —
voir plus bas).

Aucun code de l'application n'envoie vos données, et l'étiquette
« Confidentialité de l'app » de l'App Store indique « Données non
collectées ».

La seule communication de l'application est liée à l'achat intégré facultatif,
décrit plus bas : elle se fait avec la boutique de votre système (Apple ou
Google) et ne contient aucune donnée de votre carnet.

## Ce qui reste sur votre appareil

Tout ce que vous entrez : vos logements, vos équipements et leurs numéros de
série, vos garanties et leurs dates, les photos de factures et de plaques
signalétiques, les documents PDF que vous joignez, vos entretiens et leurs
échéances, vos consommables, vos échéances administratives, ainsi que vos
réglages.

Tout cela est stocké localement, dans l'espace privé de l'application, auquel
les autres applications n'ont pas accès. Désinstaller KipitHome efface ces
données de l'appareil. Restent seulement les copies que vous avez faites
vous-même (exports, sauvegarde de l'appareil — voir « Sauvegarde de votre
appareil ») et, sur iPhone et iPad, la phrase de passe des sauvegardes, que
le trousseau d'iOS peut conserver après une désinstallation.

## Les autorisations, et pourquoi

### Sur Android

- **Notifications** — vous prévenir qu'un entretien arrive à échéance ou
  qu'une garantie va expirer. Facultatif : l'application fonctionne sans.
- **Démarrage de l'appareil** — reprogrammer ces mêmes rappels après un
  redémarrage. Sans cela, tous vos rappels disparaîtraient au premier reboot.
- **Vibration** — le retour tactile des notifications.
- **Empreinte digitale / biométrie** — le verrou d'ouverture, si vous
  l'activez, avec repli sur le code ou le schéma de l'appareil. La
  vérification est faite par Android ; l'application reçoit seulement
  « c'est bon » ou « ce n'est pas bon ». Elle ne voit jamais votre empreinte
  ni votre code, et rien de biométrique n'est stocké par KipitHome.
- **Stockage, sur Android 12 et antérieurs uniquement** — un reliquat des
  bibliothèques de sélection de fichiers, pour les versions d'Android qui
  n'avaient pas encore de sélecteur système. À partir d'Android 13, elle
  n'est plus demandée du tout.

Sur Android, KipitHome ne demande **aucun accès à votre photothèque**. C'est
une distinction qui compte : une telle autorisation permettrait de parcourir
vos photos quand bon nous semble, sans que vous le sachiez.

Ce n'est pas ce qui se passe. Quand vous ajoutez une photo, une facture ou un
PDF, c'est le sélecteur d'Android — une application du système, pas la nôtre —
qui s'ouvre. Vous y désignez un fichier, et Android nous en donne l'accès, à
celui-là seulement, le temps de le copier dans l'espace privé de
l'application. Nous ne voyons jamais le reste.

C'est aussi pourquoi l'autorisation « appareil photo » n'apparaît pas sur
Android : photographier un ticket ouvre l'appareil photo du système, qui nous
renvoie l'image.

### Sur iPhone et iPad

- **Appareil photo** — iOS vous demande l'autorisation la première fois que
  vous photographiez un ticket ou une plaque depuis KipitHome. Vous pouvez la
  retirer à tout moment dans les Réglages d'iOS.
- **Photos existantes** — elles se choisissent via le sélecteur de photos
  d'iOS. KipitHome ne reçoit que la photo que vous désignez. Selon la version
  d'iOS, une demande d'accès peut s'afficher ; dans tous les cas, l'application
  ne parcourt pas votre photothèque.
- **Face ID, Touch ID ou code de l'appareil** — le verrou d'ouverture, si
  vous l'activez. La vérification est faite par iOS ; l'application reçoit
  seulement « réussite » ou « échec ». Elle ne voit ni votre visage, ni votre
  empreinte, ni votre code, et rien de biométrique n'est stocké par
  KipitHome.
- **Notifications** — iOS vous demande l'autorisation, pour vous prévenir
  qu'un entretien arrive à échéance ou qu'une garantie va expirer.
  Facultatif : l'application fonctionne sans.

## Achat intégré (KipitHome Complet)

KipitHome Complet est un achat unique et facultatif. Il est traité entièrement
par l'App Store d'Apple (iPhone et iPad) ou par Google Play (Android).

Le paiement, le compte et le reçu restent chez Apple ou Google, selon leurs
propres politiques de confidentialité. KipitHome ne voit ni votre nom, ni votre
e-mail, ni vos moyens de paiement : l'application reçoit seulement la
confirmation que l'achat est actif, et l'enregistre sur votre appareil.

« Restaurer mes achats » interroge de nouveau la boutique à votre demande.
Pour cela, l'application contacte la boutique de votre système (Apple ou
Google). C'est la seule communication de l'application, et elle ne contient
aucune donnée de votre carnet.

## Ce que l'application ne fait pas

Il n'y a **aucun compte** à créer : ni adresse e-mail, ni mot de passe, ni
profil. Rien ne vous identifie.

Il n'y a **aucune mesure d'audience**, aucun outil d'analyse, aucun rapport de
plantage automatique, aucun identifiant publicitaire, **aucune publicité**, et
aucun composant tiers qui observerait votre usage. L'application ne contient
aucune bibliothèque de ce genre.

Rien n'est vendu, loué, partagé ou transmis à qui que ce soit — non pas par
engagement, mais parce qu'il n'existe aucun mécanisme pour le faire.

## Vos sauvegardes

L'application peut exporter vos données dans un fichier, pour changer de
téléphone ou garder une copie. Ce fichier peut être **chiffré** avec une
phrase de passe que vous choisissez : AES-256-GCM, réalisé par le chiffrement
du système (CryptoKit sur iPhone et iPad, celui d'Android sur Android), avec
une clé dérivée par PBKDF2-HMAC-SHA256 à 120 000 itérations. Votre phrase de passe est conservée
dans le coffre sécurisé de votre appareil (Keystore sur Android, trousseau iOS
— Keychain — sur iPhone et iPad), jamais dans les données de l'application.

Cette phrase de passe ne peut pas être récupérée. Si vous la perdez, la
sauvegarde chiffrée est définitivement illisible — y compris par nous.

Ce fichier, c'est **vous** qui décidez où il va : dossier local, clé USB,
cloud, e-mail. À partir du moment où vous l'envoyez ailleurs, il sort de
l'application, et c'est la politique de confidentialité du service que vous
avez choisi qui s'applique.

## Sauvegarde de votre appareil

- **iPhone et iPad** : si la sauvegarde iCloud de votre appareil est activée
  (Réglages d'iOS), elle inclut les données de KipitHome, comme celles des
  autres applications. Elle est faite par Apple, selon sa propre politique de
  confidentialité ; vous pouvez la désactiver dans les Réglages d'iOS.
- **Android** : la sauvegarde automatique du système est désactivée pour
  KipitHome.

## Quand l'application ouvre autre chose

Certaines fonctions passent la main à une autre application de votre
appareil. Rien ne part sans une action de votre part, et c'est alors la
politique de cette application ou de ce service qui s'applique :

- **Sources et ressources officielles**, et **liens que vous avez saisis**
  (page d'un produit, notice en ligne) : ouverts dans votre navigateur.
- **« Signaler une erreur »** et **« Donner mon avis »** : ouvrent votre
  application de courrier avec un message pré-rempli (pour une erreur : la
  règle concernée, le pays, la date du contenu). Vous lisez le message, le
  modifiez si vous voulez, et c'est vous qui l'envoyez.
- **Appeler ou écrire à un prestataire** dont vous avez noté les
  coordonnées : ouvre votre téléphone ou votre courrier vers ce contact.
- **Partager ou exporter** (sauvegarde, PDF, export CSV, photo) : ouvre la
  feuille de partage du système, et c'est vous qui choisissez la
  destination.

Aucun contenu de votre carnet n'est joint aux messages d'erreur ou d'avis.

## Enfants

KipitHome ne s'adresse pas aux enfants et ne collecte sciemment aucune donnée
les concernant. Comme l'application ne collecte rien du tout, la question ne
se pose pas différemment pour eux.

## Vos droits

Le RGPD vous donne un droit d'accès, de rectification, d'effacement et de
portabilité de vos données. Ici, ces droits s'exercent directement dans
l'application, sans nous écrire et sans délai :

- **Accès et rectification** : tout est affiché et modifiable dans
  l'application.
- **Portabilité** : la fonction d'export produit un fichier que vous emportez.
- **Effacement** : désinstaller l'application supprime l'intégralité des
  données.

Nous ne détenons aucune copie des données de votre carnet : nous ne
pourrions ni vous les communiquer, ni les supprimer à votre place, faute de
les avoir.

**Messages que vous nous envoyez.** Si vous nous écrivez (avis, erreur,
question), nous recevons votre adresse e-mail et le contenu de votre
message. Ils servent uniquement à vous répondre et à améliorer
l'application, ne sont jamais transmis à qui que ce soit, et sont supprimés
quand l'échange n'est plus utile, ou plus tôt sur simple demande à l'adresse
ci-dessous.

## Les fiches d'entretien

KipitHome propose des fiches d'entretien — des suggestions, dont vous
choisissez la fréquence. Quand un sujet est encadré par la réglementation,
la fiche renvoie vers la source officielle belge ou française, avec la date
à laquelle ce lien a été vérifié. L'application ne calcule ni obligation ni
échéance légale, et ne représente aucune administration.

Ce contenu peut comporter des erreurs ou avoir changé. En cas de doute, c'est
la source officielle qui fait foi. KipitHome n'est pas un conseil juridique.

## Modifications

Si cette politique change, la date en haut de page est mise à jour. Comme
l'application ne peut pas vous joindre, c'est ici qu'il faut regarder.

## Contact

YoukarC@hotmail.com
