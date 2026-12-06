# Politique de confidentialité

🌐 [English version](/privacy-policy)

**Dernière mise à jour : décembre 2026**

## 1. Introduction
Cette politique de confidentialité décrit comment HydroZen collecte, utilise et protège vos données personnelles.
Elle s'applique à l'application HydroZen sur **Android** (Google Play) et **iOS / iPadOS** (App Store).

HydroZen n'a **aucun compte utilisateur** et **aucun serveur**. Tout ce que vous saisissez dans
l'application reste sur votre appareil. Les seules données qui quittent votre appareil sont décrites
ci-dessous et sont envoyées directement aux services tiers listés à la section 5.

## 2. Données collectées

### Données stockées uniquement sur votre appareil
Les données suivantes sont créées et stockées **uniquement sur votre appareil**. Elles ne sont
jamais envoyées ni à nous, ni à aucun tiers :
- Historique de consommation d'eau et objectifs quotidiens
- Informations de profil que vous saisissez (poids, âge, niveau d'activité, préférences, unités)
- Rappels et leur planification (envoyés sous forme de notifications locales sur votre appareil)
- Expériences et analyses du Labo d'Hydratation
- Données du widget d'écran d'accueil (partagées uniquement entre l'application et son widget, sur votre appareil)

Ces données sont supprimées lorsque vous désinstallez l'application. Si vous utilisez la
sauvegarde de votre appareil (sauvegarde Android ou sauvegarde iCloud de l'appareil), elles peuvent
y être incluses ; cette sauvegarde est gérée par Google ou Apple sous votre compte et selon leurs
propres politiques de confidentialité.

### Publicité (Google AdMob)
La version gratuite d'HydroZen affiche des publicités. Les utilisateurs Premium n'en voient pas.
Lorsque des publicités sont affichées, AdMob peut collecter :
- L'identifiant publicitaire (identifiant publicitaire Android, ou IDFA d'Apple uniquement si vous autorisez le suivi — voir ci-dessous)
- L'adresse IP
- Des informations sur l'appareil (modèle, version du système)
- Les interactions avec les publicités et des données de diagnostic

Les publicités ne sont personnalisées que si vous y consentez dans le message de consentement
(lorsque le RGPD s'applique).

**iOS — Transparence du suivi des apps (ATT) :** sur iPhone et iPad, HydroZen vous demande votre
autorisation avant que l'identifiant publicitaire de votre appareil (IDFA) puisse être utilisé
pour le suivi. Cette demande n'est faite que si vous n'avez pas déjà refusé les publicités
personnalisées dans le message de consentement. Si vous choisissez
**Demander à l'app de ne pas me pister**, l'IDFA n'est accessible ni à HydroZen ni à Google, et vous
ne verrez que des publicités non personnalisées. Vous pouvez modifier ce choix à tout moment dans
**Réglages → Confidentialité et sécurité → Suivi**.

### Statistiques (Firebase Analytics / Google Analytics pour Firebase)
Pour comprendre quels canaux d'acquisition amènent des utilisateurs vers HydroZen et comment
l'application est utilisée, nous collectons des événements statistiques lorsque vous y consentez :
- Source d'installation et attribution de campagne (paramètres UTM des liens Google Play, Android)
- Événements automatiques : première ouverture, début de session, écrans consultés, engagement, achats intégrés
- Événements personnalisés : partage de l'application, demande d'avis in-app demandée/terminée
- Modèle de l'appareil, version du système, version de l'application, langue, et un identifiant technique d'installation Firebase

Aucune donnée de santé, localisation précise ou identifiant personnel n'est jamais inclus dans ces
événements. La collecte dépend de votre choix dans le message de consentement (lorsque le RGPD s'applique).

### Diagnostic des plantages (Firebase Crashlytics)
Pour garantir la stabilité de l'application, nous collectons des rapports de plantage anonymes contenant :
- La trace d'exécution et la cause du plantage
- Le modèle de l'appareil, la version du système d'exploitation (Android ou iOS) et la version de l'application
- Un identifiant technique d'installation Firebase (utilisé pour regrouper les plantages ; non lié à un compte personnel)

Aucune donnée de santé, de localisation ou publicitaire n'est incluse dans les rapports de plantage.

### Météo (Institut météorologique norvégien — api.met.no)
L'ajustement de l'objectif selon la météo est **désactivé par défaut**. Lorsque vous l'activez,
la position de votre appareil est **arrondie à environ 1 km** (deux décimales de latitude et de
longitude) avant d'être envoyée à api.met.no pour obtenir la température locale. Votre position
précise ne quitte jamais votre appareil, et les coordonnées ne sont pas conservées par nous.

### Achats intégrés (HydroZen Premium)
Premium est un achat unique traité entièrement par **Google Play** (Android) ou l'**App Store** (iOS).
Nous ne recevons jamais votre nom, votre e-mail ni vos informations de paiement. L'application reçoit
uniquement la confirmation que Premium est débloqué sur votre compte.

### Données de santé et de forme (Santé Connect sur Android, Apple Santé sur iOS)
Si vous choisissez de connecter HydroZen à la plateforme santé de votre appareil, l'application demande l'accès à :

| Donnée                                     | Accès              | Pourquoi                                                    |
|--------------------------------------------|--------------------|-------------------------------------------------------------|
| Hydratation (eau)                          | Lecture / écriture | Synchroniser votre consommation d'eau avec d'autres apps    |
| Poids                                      | Lecture / écriture | Personnaliser votre objectif d'hydratation quotidien        |
| Séances d'exercice / entraînements         | Lecture            | Ajuster votre objectif selon l'intensité de l'entraînement  |
| Pas                                        | Lecture            | Ajuster votre objectif selon votre activité quotidienne     |
| Sommeil                                    | Lecture            | Ajuster votre objectif selon votre nuit de sommeil          |
| Calories totales brûlées (Android uniquement) | Lecture         | Affiner l'ajustement de l'objectif lié à l'exercice         |

Ces données sont :
- Lues et/ou écrites localement sur votre appareil via Santé Connect ou Apple Santé
- **Jamais transmises à nos serveurs** (nous n'en avons pas)
- **Jamais partagées avec des tiers**, y compris les fournisseurs de publicité et de statistiques
- **Jamais utilisées à des fins publicitaires, marketing ou d'exploration de données**
- **Jamais vendues**
- Utilisées uniquement pour fournir les fonctionnalités d'hydratation de l'application

Vous choisissez les types de données partagés et pouvez modifier ce choix à tout moment dans
l'application Santé Connect (Android) ou dans **Réglages → Santé → Accès aux données et appareils → HydroZen** (iOS).

## 3. Finalités du traitement

| Donnée                       | Finalité                                 | Base légale                                                    |
|------------------------------|------------------------------------------|----------------------------------------------------------------|
| Données sur l'appareil       | Fonctionnement de l'application          | Non transmises — restent sur votre appareil                    |
| Données AdMob                | Afficher des publicités                  | Consentement (RGPD art. 6.1.a)                                 |
| Événements statistiques      | Mesurer l'acquisition et l'utilisation   | Consentement (RGPD art. 6.1.a)                                 |
| Diagnostic des plantages     | Détecter et corriger les plantages       | Intérêt légitime (RGPD art. 6.1.f)                             |
| Position météo (~1 km)       | Ajuster l'objectif d'hydratation         | Consentement, donné en activant la fonction (RGPD art. 6.1.a)  |
| Données de santé             | Fonctionnement de l'application          | Consentement explicite (RGPD art. 9.2.a)                       |
| Confirmation d'achat         | Débloquer Premium                        | Exécution d'un contrat (RGPD art. 6.1.b)                       |

## 4. Données de santé — engagements spécifiques
Conformément à la politique Santé Connect de Google Play, aux règles de l'App Store d'Apple
(5.1.3) et aux conditions HealthKit, nous confirmons que :
- Les données de santé sont utilisées uniquement pour fournir ou améliorer les fonctionnalités santé de l'application
- Les données de santé ne sont jamais utilisées pour la publicité, les statistiques, le marketing ou par des courtiers en données
- Les données de santé ne sont jamais vendues ni partagées avec des tiers
- HydroZen n'envoie jamais de données de santé vers iCloud ni vers aucun autre service cloud
- L'accès aux données de santé est limité au strict nécessaire (minimisation des données)
- Les données de santé lues par l'application sont supprimées d'HydroZen lorsque vous la désinstallez ;
  les données présentes dans Santé Connect ou Apple Santé restent sous votre contrôle dans ces applications

## 5. Services tiers

### Google AdMob et User Messaging Platform (Google)
Utilisés pour afficher des publicités dans la version gratuite et recueillir vos choix de
consentement (RGPD / lois américaines sur la vie privée).
- Politique de confidentialité : https://policies.google.com/privacy?hl=fr
- Utilisation des données des applications par Google : https://policies.google.com/technologies/partner-sites?hl=fr
- Désactivation : https://adssettings.google.com

### Firebase Analytics / Google Analytics pour Firebase (Google)
Utilisé pour mesurer l'acquisition (quels canaux amènent des installations) et l'utilisation globale.
Lorsque le RGPD s'applique, la collecte est refusée par défaut et n'est activée qu'après votre
consentement via le message de consentement. Les données collectées se limitent à la source
d'installation, aux événements de session/écran et à un identifiant technique d'installation ;
aucune donnée de santé, de localisation ou personnelle n'est incluse.

Lorsque le RGPD s'applique, vous pouvez modifier ou retirer votre consentement à tout moment depuis
**Profil → Gérer le consentement**.

- Politique de confidentialité : https://firebase.google.com/support/privacy

### Firebase Crashlytics (Google)
Utilisé pour détecter et diagnostiquer les plantages afin de les corriger.
Les données collectées se limitent aux traces d'exécution, aux versions de l'appareil, du système
et de l'application, et à un identifiant technique d'installation ; aucune donnée de santé, de
localisation ou publicitaire n'est incluse.
- Politique de confidentialité : https://firebase.google.com/support/privacy
- Désactivation : **Profil → Rapports de plantage**

### Institut météorologique norvégien (api.met.no)
Utilisé pour obtenir la météo locale lorsque vous activez l'ajustement de l'objectif selon la météo.
Vos coordonnées approximatives (arrondies à environ 1 km) sont envoyées à api.met.no à chaque
recherche de température.
- Politique de confidentialité : https://www.met.no/en/About-us/privacy

### Google Play et l'App Store
Traitent les achats Premium et la distribution de l'application selon leurs propres politiques de confidentialité.
- Google : https://policies.google.com/privacy?hl=fr
- Apple : https://www.apple.com/fr/legal/privacy/

### Santé Connect (Android) et Apple Santé (iOS)
Plateformes locales de l'appareil utilisées pour lire/écrire des données de santé, avec votre autorisation.
- Santé Connect : https://support.google.com/googleplay/answer/12954039?hl=fr
- Apple Santé : https://www.apple.com/legal/privacy/data/fr/health-app/

## 6. Durée de conservation
- **Données sur l'appareil** (historique, profil, rappels, données de santé lues par l'application) :
  conservées sur votre appareil jusqu'à ce que vous les supprimiez dans l'application ou désinstalliez celle-ci
- **Données AdMob** : gérées par Google selon sa propre politique de conservation
- **Données statistiques** : conservées par Google Analytics pendant 14 mois au maximum
- **Rapports de plantage** : conservés 90 jours au maximum
- **Position météo** : non conservée par nous ; la politique de conservation de met.no s'applique à leurs journaux

## 7. Vos droits (RGPD)
Vous disposez du droit :
- **D'accès** à vos données personnelles
- **De rectification** des données inexactes
- **D'effacement** de vos données
- **De retrait du consentement** à tout moment depuis **Profil → Gérer le consentement** (lorsque le RGPD s'applique)
- **D'opposition** aux rapports de plantage à tout moment depuis **Profil → Rapports de plantage**
- **D'introduire une réclamation** auprès de votre autorité de protection des données (par exemple la CNIL en France)

Comme HydroZen n'a ni compte ni serveur, la plupart de vos données n'existent que sur votre appareil :
vous pouvez les consulter, les modifier ou les supprimer directement dans l'application, ou tout
supprimer en la désinstallant. Les données de santé peuvent être gérées ou supprimées directement
dans Santé Connect (Android) ou Apple Santé (iOS). Pour les données détenues par Google (publicité,
statistiques, rapports de plantage), contactez-nous et nous vous aiderons dans votre demande.

## 8. Sécurité des données
Nous ne stockons vos données sur aucun serveur. Votre historique, votre profil et vos données de
santé restent sur votre appareil, protégés par la sécurité de celui-ci et par le système
d'autorisations de Santé Connect (Android) ou de HealthKit (iOS). Les données envoyées aux services
tiers (section 5) sont chiffrées pendant leur transfert (HTTPS).

## 9. Enfants
Cette application n'est pas destinée aux enfants de moins de 13 ans.
Nous ne collectons pas sciemment de données concernant des enfants.

## 10. Modifications de cette politique
Nous pouvons mettre à jour cette politique périodiquement.
La date de « Dernière mise à jour » en haut de page reflète toute modification.
La poursuite de l'utilisation de l'application après une modification vaut acceptation.

## 11. Contact
Pour toute question relative à la confidentialité :
contact@hydrozen.app

En cas de divergence entre les versions, la version anglaise fait foi.
