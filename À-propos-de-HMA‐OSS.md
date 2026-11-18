_This translation is made by [Sib64](mailto:64philou@gmail.com), all credits goes to them. I only converted their translation from docx to md._

## Pourquoi HMA-OSS?

Le projet original Hide My Applist [est désormais en code fermé](https://github.com/Dr-TSNG/Hide-My-Applist?tab=readme-ov-file#copyright-notice) et son dernier code ne contenait pas certaines des dernières modifications. J’ai donc créé ce fork [à partir du dernier commit open source](https://github.com/Dr-TSNG/Hide-My-Applist/commit/cf85249fa80c50b89ae99fe1a77f0a5dfc5b695a) afin de le faire revivre en open source. Mais comme j’ai ajouté bien plus que la simple dissimulation de la liste des applications, j’ai décidé de renommer Applist en Ass, et le nom final est Hide My Ass - Open Source Software. J’ai également conçu un nouveau logo pour illustrer ce nom: une jeune fille de dessin animé cache ses fesses derrière un mur. (J’espère que les gars de HideMyAss ne me poursuivront pas en justice 🙏)

## Quelles sont les différences entre «Hide My Applist» et «HMA-OSS»?

- Logiciel open source sous licence AGPL-3.0
- [Protection contre le lancement d’activités](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#protection-contre-le-lancement-dactivit%C3%A9s) au lieu d’un filtre d’intentions agressif
- [Usurpation de la source d’installation](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#usurpation-de-la-source-dinstallation) pour les applications utilisateur et système (remplace BetterKnownInstalled)
- [Préréglages d’application](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#pr%C3%A9r%C3%A9glages-de-lapplication)
- [Préréglages des paramètres](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#pr%C3%A9r%C3%A9glages-de-param%C3%A8tres)
- Modèles de paramètres (plus flexibles que ceux proposés par SettingsFirewall; permettent également de remplacer les préréglages)
- [Isolation des données d'application sans propriété et isolation complète des données d'application avec option d'exclusion des applications système](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#isolement-sans-support)
- [Ignorer le masquage automatique d’une application par les services Google Play si ce masquage présente un risque](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#protection-des-paquets-%C3%A0-risque) (corrige les problèmes de plantage, etc.)
- Option expérimentale de [restriction des autorisations Zygote](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#restriction-des-autorisations-zygote)
- Option supplémentaire de liste d’applications opposées à ajouter: 
  - Plus d’applications visibles en mode liste noire
  - Plus d’applications invisibles en mode liste blanche
- Refonte de l'écran d'accueil et de certains autres écrans
- [Filtrage des journaux par catégories](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#filtrer-les-cat%C3%A9gories-de-journaux)
- [Assistant de configuration groupée](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#assistant-de-configuration-group%C3%A9e) (application d’une configuration à plusieurs applications)
- Prise en charge de la gestion du profil professionnel et de l'espace privé

## Exemple de configuration de base

<pre>
Gérer les applications >
  Sélectionnez l'application cible >
    Activez l'option «Masquer» >
    Appuyez sur «Configuration du modèle» >
      Appuyez sur «Utiliser les préréglages X» >
        Sélectionnez les éléments suivants :
        - Applications de détection/vérification
        - Gestionnaires de root/applications rootées
        - Applications Shizuku/Dhizuku
        - Applications suspectes
        - Modules LSPosed/Xposed
      Appuyez sur «Utiliser les préréglages X» >
        Sélectionnez les éléments suivants:
        - Accessibilité
        - Options pour les développeurs
    Revenez ensuite à l'écran «Gérer les applications» (ou à l'écran d'accueil) de HMA-OSS
</pre>

### Protection contre le lancement d'activités

Certaines applications de détection (par exemple Disclosure, Native Detector, etc.) utilisent les noms des composants et tentent de lancer des activités pour trouver votre liste d’applications cachées. La «Protection contre le lancement d’activités» bloque simplement cet accès pour les applications ciblées et tente de préserver la confidentialité de votre liste d’applications. Cette protection est activée par défaut, mais vous pouvez la désactiver globalement ou inverser la sélection globale pour chaque application.

#### Comment fonctionne le bouton d’inversion?

- Si vous avez activé la protection de manière globale, ce bouton désactivera la protection pour l’application ciblée.
- Si vous avez désactivé la protection de manière globale, ce bouton activera la protection pour l'application ciblée.

### Usurpation de la source d’installation

Il s’agit d’une méthode permettant de contourner la détection de la source d’installation, mais cette méthode n’endommagera pas votre fichier packages.xml et ne s’applique qu’à l’application ciblée. Cette option vous permet également de supprimer le statut UNKNOWN_INSTALLED.

### Préréglages de l'application

Vous en avez assez de créer des modèles puis de les appliquer à vos applications? Il existe une solution appelée «préréglages»! Cette option fonctionne comme un modèle de liste noire mis à jour de manière semi-automatique. Il existe pour l'instant plusieurs catégories:

- Applications d'accessibilité (les applications non système sont répertoriées ici)
- Applications pour ROM personnalisées (LineageOS, EvolutionX, AOSPA, … applications système)
- Applications de détection
- Applications rootées/gestionnaires de root (gestionnaires de noyau, gestionnaires de root et éventuellement applications rootées)
- Applications Shizuku/Dhizuku (Shizuku, Dhizuku et applications dépendantes de Shizuku/Dhizuku)
- Applications suspectes (gestionnaires de fichiers (y compris ceux pour appareils rootés), éventuellement des applications non rootées mais pouvant être suspectes)
- Modules LSPosed/Xposed (liste des modules LSPosed/Xposed mise à jour automatiquement)

### Préréglages de paramètres

Vous en avez assez d'installer tout un tas de modules pour masquer certains paramètres et les configurer séparément pour différentes applications?

Les «préréglages de paramètres» sont la solution qu'il vous faut! Il existe pour l'instant plusieurs catégories:

- Accessibilité (masquer tous les paramètres liés à l'accessibilité, masquer les applications d'accessibilité activées)
- Options pour les développeurs (options pour les développeurs, adb – vous devrez masquer les propriétés manuellement car [HMA-OSS ne peut pas le faire](https://github.com/frknkrc44/HMA-OSS/wiki/%C3%80-propos-de-HMA%E2%80%90OSS#remarques-suppl%C3%A9mentaires))
- Méthode de saisie (configurable via les modèles de paramètres – Gboard par défaut)

### Isolement sans support

Cette option a été développée pour améliorer les techniques d’isolement d’Android. Pour l’instant, vous ne pouvez que les activer de force. Il est également recommandé de sélectionner «Exclure les applications système» dans la section «Isolation des données des applications Vold» afin d'éviter les bootloops ou les temps de démarrage trop longs.

Notez que les commutateurs de l'écran des paramètres ne rétablissent pas les valeurs par défaut du système, mais activent de force l'isolation. Vous verrez «Remplacé» au lieu de «Activé» si vous activez ces commutateurs. Par ailleurs, cette option ne fonctionnerait pas sur les ROM d'origine Samsung en raison de modifications inutiles apportées au code source par les développeurs de Samsung. Vous pouvez toutefois utiliser les valeurs de propriété pour l'activer manuellement sur ces ROM.

### Protection des paquets à risque

Si une application se connecte aux services Play par n’importe quel moyen et que vous la masquez aux services Play, cette application peut planter ou devenir inutilisable. Un correctif a été ajouté pour éviter ce problème. Le processus d’analyse s’exécute au démarrage et lors des mises à jour des paquets.

### Restriction des autorisations Zygote

Si une application abuse d’une autorisation superflue pour tenter d’accéder à vos droits root, voici la solution! Elle consiste essentiellement à supprimer certaines autorisations accordées avant le lancement de l’application. Vous trouverez des descriptions des types d’autorisations dans la documentation AOSP:

- **SDCARD_RW_GID**: Définit le GID du groupe autorisé à écrire sur le support de stockage interne. (indicateur sdcardfs)
- **MEDIA_RW_GID**: Définit le GID du groupe autorisé à écrire sur le stockage multimédia interne. (indicateur fuse)
- **PACKAGE_INFO_GID**: Accès aux détails des paquets installés. (Il semble qu'aucune application ne l'utilise, mais il a tout de même été ajouté à titre de solution)
- **EXTERNAL_STORAGE_GID**: GID donnant accès aux volumes USB OTG (peu fiables) sur /mnt/media_rw/`<volume>`
- **EXT_DATA_RW_GID**: GID donnant accès en écriture aux répertoires de données privés des applications sur le stockage externe (utilisé uniquement sur les appareils sans sdcardfs).
- **EXT_OBB_RW_GID**: GID donnant accès en écriture aux répertoires OBB privés des applications sur le stockage externe (utilisé uniquement sur les appareils ne disposant pas de sdcardfs).
- **INET_GID**: GID correspondant à l'autorisation INTERNET. Doit correspondre à la valeur de AID_INET. **(peut provoquer des plantages, à utiliser avec précaution)**
- **SHARED_USER_GID**: Définit le GID partagé par toutes les applications s'exécutant sous le même profil. **(bloque tout accès à /sdcard)**

**REMARQUE**: il existe aujourd’hui de meilleures solutions pour masquer des fichiers et des dossiers dans un environnement FUSE. Vous pouvez consulter le projet [FuseHide](https://github.com/XiaoTong6666/FuseHide).

### Filtrer les catégories de journaux

N'oubliez pas que les compteurs ne comptabilisent que le nombre d'interceptions.

- Gestionnaire de paquets (📦)
- Lancement d’activités (🚀)
- Paramètres (⚙️)
- Usurpation de l'installateur (icône du Market)
- Autres (❔)

### Assistant de configuration groupée

Vous en avez assez d'appliquer les mêmes configurations une par une à différentes applications? Cette option vise à simplifier ce processus. Il vous suffit de sélectionner les applications, de modifier une configuration, puis d'appuyer sur le bouton «Appliquer» :) Elle s'appliquera à plusieurs applications en même temps!

## Remarques supplémentaires

- **Ce module ne peut pas fonctionner avec LSPatch**, car il utilise des hooks du framework système et ne peut pas fonctionner sans accès root.
- Ce module ne peut pas usurper des propriétés, car:
  - Il provient de `la bibliothèque libc`, et non d’un service partagé. [(code source)](https://github.com/aosp-mirror/platform_bionic/blob/main/libc/system_properties/system_properties.cpp)
  - HMA-OSS ne peut pas intercepter les applications pour les empêcher de tenter de lire des propriétés, car l'interception se fait uniquement au niveau du framework système; de plus, l'interception au niveau des applications génère des points de détection en raison de la modification de l'espace mémoire, ce qui en fait une solution loin d'être idéale.
- Ce module ne peut pas corriger les détections FUSE stat, ZWC ou Ignorable CodePoint, car il s'agit de problèmes liés au système de fichiers qui ne relèvent pas du champ d'application de HMA-OSS.
- Cette application a uniquement besoin d’une connexion Internet pour:
  - Vérifier la présence de nouvelles mises à jour
  - Charger les images du traducteur

## Mode «Sick»

Cette modification a été apportée à la suite de nombreux signalements d'incompatibilité, afin de garantir que ce module ne provoque aucun problème de compatibilité avec les autres. Les modules répertoriés présentent de graves conflits, et ce module refuse de s'exécuter si l'un d'entre eux est détecté:

- Hide My Applist (HMA)
- Hide My AppList (HMAL)
- Privacy Space

Ce message peut également s'afficher lorsque le module plante. Vérifiez les journaux et envoyez-les-nous si vous voyez la mention «Sick mode» sans le bouton «Fix the issue». Nous essaierons de trouver une solution.

## Dépannage

**Q:** Je ne parviens pas à ajouter, modifier ou supprimer quoi que ce soit, ni à voir les applications cibles après avoir utilisé l'outil de masquage en un clic.

**R:** Ouvrez un terminal et exécutez cette commande:

<pre>
su
chmod system:system -R /data/misc/hide_my_applist*
</pre>

puis ouvrez l'application et appuyez longuement sur l'indicateur d'état, ou redémarrez simplement votre téléphone pour vous en assurer.

**Q:** Les détecteurs Chunqiu indiquent «Le masquage de la liste des applications est actif (2)»

**R:** Ce projet n'acceptera aucun rapport de bogue contenant cette détection spécifique, car elle ne relève pas du champ d'application de mon module. Vous n'avez pas à vous inquiéter de cette détection; aucune des véritables applications n'essaie de détecter cela à un niveau aussi profond. Vous pouvez utiliser d'autres modules pour résoudre ce problème, mais leur fonctionnement n'est pas garanti.
