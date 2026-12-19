🇺🇸 [English](FAQ.md) | 🇩🇪 [Deutsch](FAQ_de.md) | 🇪🇸 [Español](FAQ_es.md) | 🇫🇷 **Français** | 🇮🇹 [Italiano](FAQ_it.md) | 🇯🇵 [日本語](FAQ_ja.md) | 🇰🇷 [한국어](FAQ_ko.md) | 🇨🇳 [简体中文](FAQ_zh-Hans.md) | 🇹🇼 [繁體中文](FAQ_zh-Hant.md)

# FAQ Trackless Links

**Foire aux questions et guide d'utilisation**

Bienvenue ! Ce guide vous aidera à tirer le meilleur parti de Trackless Links et répond aux questions les plus courantes.

---

## Contexte : pourquoi des URL propres comptent

Quand Tim Berners-Lee a inventé le World Wide Web en 1989, les URL étaient conçues comme de simples adresses : un moyen de retrouver un document sur un serveur. Une URL comme `boutique.com/chaussures` indiquait exactement où vous alliez.

Aujourd'hui, les URL sont devenues des outils de surveillance.

### L'économie cachée de vos clics

Chaque fois que vous cliquez sur un lien dans un e-mail, touchez une publication sur les réseaux sociaux ou suivez un résultat de recherche, du code supplémentaire est ajouté à l'URL. Ces paramètres de suivi transforment une simple adresse en un rapport détaillé sur vous :

```
shop.com/shoes?utm_source=newsletter&utm_campaign=spring_sale&utm_medium=email&fbclid=IwAR3x...&mc_eid=abc123
```

Cette unique URL révèle à plusieurs entreprises :
- Que vous venez d'une newsletter (et non du site directement)
- Que vous avez répondu à la campagne « spring sale »
- Que Facebook sait que vous avez cliqué sur ce lien précis
- Que la plateforme de marketing par e-mail a enregistré votre identifiant d'abonné

Rien de tout cela ne change la page que vous voyez. Cela change seulement ce que les entreprises apprennent sur vous.

### Comment fonctionnent les paramètres de suivi

Le point d'interrogation (?) dans une URL sépare l'adresse de la page de ses paramètres. Tout ce qui suit le point d'interrogation est constitué de métadonnées, et les entreprises ont normalisé tout cela en un véritable système de surveillance :

| Paramètre | Qui l'utilise | Ce qu'il révèle |
|-----------|---------------|-----------------|
| `utm_source` | Marketeurs en général | Le site ou la plateforme qui vous a envoyé |
| `utm_campaign` | Marketeurs en général | La publicité ou l'e-mail précis sur lequel vous avez cliqué |
| `fbclid` | Facebook/Meta | Votre identifiant Facebook et votre comportement de clic |
| `gclid` | Google | Votre profil publicitaire Google |
| `mc_eid` | Mailchimp | Votre identité d'abonné e-mail |
| `ttclid` | TikTok | Votre profil publicitaire TikTok |
| `msclkid` | Microsoft/Bing | Votre profil publicitaire Microsoft |

Quand vous partagez un lien avec des amis, vous partagez souvent aussi ces paramètres, permettant aux entreprises de pister non seulement vous, mais aussi tous ceux qui cliqueront sur le lien transféré.

### Le coût pour votre vie privée

Ce suivi se fait de manière invisible, mais les conséquences sont réelles :

**Profilage inter-sites** : Des entreprises comme Facebook et Google voient votre activité sur des millions de sites et bâtissent des profils détaillés de vos centres d'intérêt, de vos achats et de vos habitudes.

**Discrimination tarifaire** : Certains commerçants utilisent les données de suivi pour afficher des prix différents selon la disposition à payer perçue de chaque utilisateur.

**Bulles de filtres** : Les plateformes publicitaires utilisent votre historique de clics pour décider quel contenu vous montrer, ce qui peut limiter votre exposition à des points de vue variés.

**Fuites de données** : Toute entreprise qui stocke vos données de suivi est une cible potentielle. Moins on collecte de données, moins on peut en voler.

### Ce que fait Trackless Links

Trackless Links intercepte les URL avant leur chargement et supprime les paramètres de suivi. L'URL nettoyée vous mène toujours à la même page, sans diffuser votre empreinte numérique.

Avant : `amazon.com/dp/1119737281?tag=influencer-20&ref=pd_sl_abc&utm_source=instagram`

Après : `amazon.com/dp/1119737281`

Cela se produit automatiquement pour chaque lien dans Safari, redonnant aux URL ce qu'elles devaient être : de simples adresses, rien de plus.

---

## Pour bien démarrer

### De quelle version ai-je besoin ?

**Trackless Links Pro** fonctionne sur iPhone, iPad et Mac. Un seul achat couvre les trois.

**Trackless Links** fonctionne uniquement sur iPhone et iPad. Une seule app suffit au quotidien.

Si vous avez déjà acheté Trackless Links et souhaitez passer à Pro pour utiliser l’app sur Mac, ouvrez le [pack de mise à niveau](https://apps.apple.com/app-bundle/id1850924833) dans l’App Store. Apple calcule le prix qui vous est proposé en fonction de vos achats précédents éligibles. Vérifiez le montant affiché avant de confirmer votre achat.

Avant de supprimer Trackless Links de votre iPhone ou iPad, ouvrez Pro sur ce même appareil et vérifiez vos réglages, notamment les services d’archives sélectionnés.

Si les deux sont installées, **Ouvrir l'app** dans l'extension Safari de chacune ouvre sa propre app.

### Comment activer l'extension Safari ?

Ouvrez une première fois l’app installée. Chaque app dispose de sa propre extension Safari. Si vous avez installé les deux apps, activez uniquement l’extension de celle que vous souhaitez utiliser.

- **iPhone ou iPad :** Accédez à **Réglages → Apps → Safari → Extensions** et activez **Trackless Links** ou **Trackless Links Pro** selon l’app que vous utilisez. Sous iOS ou iPadOS 17 ou une version antérieure, accédez à **Réglages → Safari → Extensions**.
- **Mac :** Dans Safari, choisissez **Safari → Réglages → Extensions** et cochez la case **Trackless Links Pro**.

Autorisez l’extension à accéder au contenu des pages sur les sites où vous souhaitez qu’elle nettoie les liens.

### Pourquoi l'extension ne fonctionne-t-elle pas ?

Vérifiez que l’extension de votre app est activée et qu’elle est autorisée à accéder à ce site. Si vous venez de modifier l’un de ces réglages, rechargez la page dans Safari.

### Faut-il configurer quelque chose pour commencer ?

Non. Trackless Links fonctionne dès l'installation avec des réglages par défaut judicieux :
- Les paramètres de suivi sont supprimés automatiquement
- Plus de 20 redirections prédéfinies sont prêtes à l'emploi (vous activez celles que vous voulez)
- Tous les tweaks sont opt-in : n'activez que ce dont vous avez besoin

---

## Confidentialité et filtres de suivi

### Quels paramètres de suivi sont supprimés ?

Trackless Links supprime les codes de suivi courants comme :
- `utm_source`, `utm_medium`, `utm_campaign` (attribution marketing)
- `fbclid` (identifiant de clic Facebook)
- `gclid` (identifiant de clic Google)
- `msclkid` (identifiant de clic Microsoft/Bing)
- Et bien d'autres

Vous pouvez consulter la liste complète dans l'onglet **Filtres** et y ajouter vos propres paramètres.

### Comment ajouter un paramètre de suivi personnalisé ?

1. Ouvrez l'application Trackless Links
2. Allez dans l'onglet **Filtres**
3. Touchez le bouton **+**
4. Entrez le nom du paramètre (par exemple `mon_traqueur`)
5. Touchez **Enregistrer**

La prochaine fois que vous visiterez une URL contenant ce paramètre, il sera automatiquement retiré.

### Puis-je désactiver temporairement la suppression du suivi ?

Oui. Dans l'onglet **Filtres**, vous pouvez activer ou désactiver chaque filtre individuellement. Vous pouvez aussi désactiver toute la suppression en désactivant tous les filtres.

Le moyen le plus rapide de désactiver Trackless Links sur un seul site est **Mettre en pause sur ce site** dans le menu Trackless Links de Safari. Consultez **Un site web ne fonctionne pas correctement avec Trackless Links**.

### Pourquoi `si=` reste-t-il dans les liens YouTube ?

Des paramètres comme `si` (YouTube, Spotify), `igsh` (Instagram) ou `s`, `t` et `a` (X) sont des identifiants de partage : la plateforme les ajoute quand quelqu'un partage un lien, et sait ainsi de quel partage vient chaque clic. D'autres sites utilisent ces mêmes noms courts à d'autres fins, c'est pourquoi Trackless Links ne les supprime pas partout. Dans l'app, activez **Réglages** → **Confidentialité et nettoyage** → **Supprimer les identifiants de partage** pour les supprimer sur YouTube, Spotify, Instagram, TikTok et X.

---

## Redirections

### Que sont les redirections et pourquoi les utiliser ?

De nombreux sites populaires collectent énormément de données sur leurs utilisateurs. Les redirections vous permettent d'être automatiquement renvoyé vers des alternatives respectueuses de votre vie privée, qui proposent le même contenu sans la surveillance.

**Frontends respectueux de la vie privée** : Des projets comme Nitter (pour Twitter/X), Invidious (pour YouTube) et Libreddit (pour Reddit) affichent les contenus des grandes plateformes sans vous connecter ni suivre votre comportement. Vous obtenez le contenu, eux n'obtiennent pas vos données.

**Préférences d'interface** : old.reddit.com propose l'interface classique appréciée par beaucoup. Certains sites d'actualités ont des versions mobiles plus épurées. Les redirections vous permettent d'atterrir toujours sur votre version préférée.

**Routage régional** : Redirigez automatiquement les domaines internationaux vers votre version locale, ou inversement.

### Comment activer une redirection prédéfinie ?

1. Ouvrez l'application et allez dans **Redirections**
2. Parcourez la liste des règles prédéfinies
3. Activez l'interrupteur à côté de la règle choisie
4. La redirection est active immédiatement, sans redémarrage

### Comment créer une redirection personnalisée ?

1. Allez dans l'onglet **Redirections**
2. Touchez le bouton **+**
3. Saisissez :
   - **Motif** : L'URL DE laquelle vous souhaitez rediriger (par exemple `reddit.com`)
   - **Remplacement** : Vers où rediriger (par exemple `old.reddit.com`)
   - **Titre** (facultatif) : Un nom convivial pour la règle
4. Touchez **Enregistrer**

Vous pouvez utiliser des correspondances exactes ou des expressions régulières (regex) pour des motifs avancés.

### Puis-je utiliser des groupes de capture regex et des variables ?

Oui. Encadrez la portion de motif que vous souhaitez conserver entre parenthèses `()` et référencez-la dans le remplacement via `$1`, `$2`, etc.

**Exemple : ouvrir les liens professionnels dans Microsoft Edge**

- Motif : `(https?://.*mondomaineboulot.*)`
- Remplacement : `microsoft-edge:$1`

Cela capture l'URL correspondante complète dans le groupe 1 et la colle après `microsoft-edge:`, pour que le lien s'ouvre dans Edge plutôt que dans Safari.

**Exemple : forcer le domaine Amazon France**

- Motif : `https://www\.amazon\.com/(.*)`
- Remplacement : `https://www.amazon.fr/$1`

Vous pouvez utiliser plusieurs groupes de capture dans la même règle (`$1`, `$2`, ...). Trackless Links se comporte ainsi comme Velja pour le routage des liens vers tel ou tel navigateur ou application selon le domaine.

### Puis-je réorganiser mes règles de redirection ?

Oui. L'ordre est important car la première règle qui correspond l'emporte. Pour réorganiser :

1. Allez dans **Redirections**
2. Maintenez une règle enfoncée et faites-la glisser
3. Votre priorité est enregistrée automatiquement

### Ma redirection ne fonctionne pas. Que se passe-t-il ?

Vérifiez ces points fréquents :

- La règle est-elle **activée** ? (interrupteur sur on)
- Le motif est-il correct ? (commencez par tester une correspondance exacte simple)
- Une autre règle correspond-elle avant ? (vérifiez l'ordre des règles)
- Testez-vous bien dans Safari ? (l'extension ne fonctionne que dans Safari, pas dans d'autres navigateurs)

---

## Tweaks

### Que sont les tweaks ?

Les sites modernes restreignent souvent ce que vous pouvez faire dans votre propre navigateur. Ils désactivent la sélection de texte pour empêcher la copie, lancent automatiquement les vidéos pour gonfler les statistiques d'engagement et affichent des pop-ups intrusives pour vous empêcher de partir.

Les tweaks vous redonnent le contrôle. Trackless Links inclut plus de 20 modifications de navigateur réparties en six catégories.

Tous les tweaks sont opt-in : c'est vous qui choisissez ceux à activer.

### Liste complète des tweaks

#### Lecture et interaction

| Tweak | Ce qu'il fait |
|-------|--------------|
| **Désactiver les boîtes de dialogue « Voulez-vous vraiment quitter ? »** | Évite les pénibles « Voulez-vous vraiment quitter cette page ? » lors de la navigation ou de la fermeture d'un onglet. |
| **Désactiver l'ouverture forcée dans de nouveaux onglets (target=_blank)** | Empêche les sites de forcer l'ouverture des liens dans de nouveaux onglets (target="_blank"). Les liens s'ouvrent par défaut dans le même onglet. |
| **Ignorer les fragments #:~:text** | Supprime les fragments #:~:text= de style Chrome dans les URL afin que les pages ne défilent pas automatiquement vers le texte surligné. |

#### Blocage des bannières de cookies et de consentement

Consultez la section dédiée [Blocage des bannières de cookies et de consentement](#blocage-des-banni%C3%A8res-de-cookies-et-de-consentement) ci-dessous pour tous les détails sur les modes disponibles, le fonctionnement et le dépannage.

| Tweak | Ce qu'il fait |
|-------|--------------|
| **Bloquer les invites navigateur et apps** | Masque les bannières « Télécharger Chrome », « Passer à Edge » et « Ouvrir dans l'app », y compris les boutons « Ouvrir l'app » sur Reddit, YouTube, Instagram, LinkedIn et Google. |

#### Commandes multimédias

| Tweak | Ce qu'il fait |
|-------|--------------|
| **Toujours afficher les commandes de lecture** | Force les contrôles natifs du navigateur sur les lecteurs audio et vidéo, même quand les sites les masquent. |
| **Bloquer la lecture automatique** | Arrête la vidéo et l'audio qui démarrent sans action de votre part, y compris quand une page lance le lecteur par script. Ce que vous lancez vous-même se lit normalement. |
| **Appliquer la vitesse par défaut** | Règle tous les médias sur votre vitesse de lecture préférée (de 0,5x à 3,0x). |
| **Conserver la vitesse pendant la session** | Si le site ou le lecteur change la vitesse, Trackless Links la rétablit à votre valeur par défaut. |
| **Mettre en pause tout le contenu multimédia au chargement de la page** | Met en pause chaque élément audio et vidéo au chargement d'une page. |
| **Activer l'image dans l'image** | Rétablit le mode PiP sur les sites qui tentent de le désactiver. Ajoute un bouton PiP direct en un appui dans le lecteur YouTube et une action universelle **Image dans l’image** dans la fenêtre contextuelle Trackless de Safari sur n'importe quelle page vidéo. Sur YouTube, le balayage vers l'accueil, le verrouillage et l'appui long fonctionnent toujours. |

#### Confidentialité et nettoyage

| Tweak | Ce qu'il fait |
|-------|--------------|
| **Nettoyer les URL que vous copiez** | Supprime les paramètres de suivi des liens contenus dans le texte que vous sélectionnez et copiez sur une page web. La commande **Copier le lien** du menu contextuel de Safari n'est pas concernée ; utilisez pour cela **Nettoyer et copier** dans la feuille de partage. |
| **Contourner les redirecteurs courants** | Résout les liens qui contiennent leur destination dans l'URL (Facebook, Reddit, Google, Outlook Safe Links, suivi de clics AWS dont `/L0/` et `/CL0/`) et y accède directement - dans Safari, la feuille de partage et Raccourcis. Les raccourcisseurs opaques comme t.co ou bit.ly ne sont pas résolus automatiquement, car cela obligerait à contacter le service avant vous ; dans la feuille de partage, vous pouvez les résoudre avec **Résoudre**. |
| **Supprimer les identifiants de partage** | Supprime les identifiants de partage que YouTube, Spotify, Instagram, TikTok et X ajoutent aux liens quand vous les partagez, comme `si` ou `igsh`. Appliqué uniquement sur ces sites, car les mêmes noms courts signifient autre chose ailleurs. Désactivé par défaut. Fonctionne dans Safari, la feuille de partage et Raccourcis. |
| **Garder les liens dans Safari** | Force les liens des domaines configurés à s'ouvrir dans Safari plutôt que dans l'application installée. Inclut une liste par domaine avec Instagram, X (Twitter), YouTube, TikTok, Reddit, LinkedIn, Pinterest et Spotify. Toutes les entrées sont désactivées par défaut. Vous pouvez aussi ajouter vos propres domaines. |

#### Réglages supplémentaires

| Tweak | Ce qu'il fait |
|-------|--------------|
| **Désactiver les limites de zoom de la page** | Supprime les restrictions de zoom sur les sites peu adaptés au mobile. |
| **Forcer le mode sombre** | Applique une inversion de couleurs intelligente pour créer des thèmes sombres sur n'importe quel site. Préserve images et vidéos tout en transformant textes et arrière-plans. |
| **Désactiver les animations** | Réduit ou supprime les animations et transitions CSS. Utile pour l'accessibilité et la concentration. |

#### Avancé (peut affecter certains sites)

Dans l'app, cette section est repliée. Lorsqu'un de ses interrupteurs est activé, elle indique combien.

| Tweak | Ce qu'il fait |
|-------|--------------|
| **Autoriser la sélection et la copie de texte (contourner les blocages du site)** | Réactive la sélection, la copie, le collage et le menu contextuel sur les sites qui tentent de les bloquer. Si les menus d'une app web se comportent mal avec cette option, mettez Trackless Links en pause sur ce site. |
| **Autoriser le glisser-déposer et le glissement de texte** | Restaure le glisser de texte et le glisser-déposer par défaut sur les sites qui les bloquent. |
| **Forcer les barres de défilement visibles** | Rend les barres de défilement toujours visibles au lieu de les masquer automatiquement. Peut entrer en conflit avec certaines mises en page. |
| **Bloquer window.close()** | Empêche les sites de fermer votre onglet ou votre fenêtre via JavaScript. |

### Comment activer les tweaks ?

1. Allez dans l'onglet **Réglages**
2. Parcourez les options disponibles
3. Activez ou désactivez chaque tweak
4. Les changements s'appliquent immédiatement

Les interrupteurs qui peuvent affecter certains sites se trouvent dans la section **Avancé (peut affecter certains sites)**, vers le bas. Elle est repliée ; touchez-la pour la déplier. **Restaurer les valeurs par défaut**, tout en bas de l'onglet, réinitialise tous les réglages (consultez **Comment réinitialiser tous les réglages ?**).

### Comment réinitialiser tous les réglages ?

En bas de l'onglet **Réglages**, touchez **Restaurer les valeurs par défaut** et confirmez. Tous les réglages sont désactivés, y compris la gestion des bannières de cookies, et la vitesse par défaut revient à 1,0×. La recherche d'archives est réactivée. Les filtres, les redirections, les services d'archives et les domaines « Ouvrir dans Safari » ne sont pas modifiés.

### Pourquoi un tweak ne fonctionne-t-il pas sur un site précis ?

Certains sites combattent activement les modifications. Si un tweak ne fonctionne pas :

- Le site utilise peut-être des techniques anti-modification agressives
- Essayez de désactiver d'autres extensions pour écarter tout conflit
- Si Trackless Links empêche le site de fonctionner, mettez-le en pause sur ce site (voir **Un site web ne fonctionne pas correctement avec Trackless Links** dans Dépannage)
- Signalez le problème sur GitHub. Nous améliorons constamment la compatibilité.

### Quelle est la différence entre « Toujours afficher les commandes de lecture » et « Bloquer la lecture automatique » ?

- **Toujours afficher les commandes de lecture** : Affiche les commandes vidéo et audio standard même quand le site les masque
- **Bloquer la lecture automatique** : Arrête la vidéo et l'audio qui démarrent sans action de votre part

Vous pouvez les utiliser ensemble pour un contrôle maximal.

### Comment utiliser l'image dans l'image sur YouTube et dans Safari ?

Avec **Réglages** → **Commandes multimédias** → **Activer l'image dans l'image** activé (optionnel, désactivé par défaut), Trackless Links lance l'image dans l'image en un geste sur YouTube et sur toute page vidéo dans Safari :

- **Bouton direct dans le lecteur YouTube** : touchez le nouveau bouton PiP directement dans les commandes du lecteur YouTube sur iPhone, iPad ou Mac.
- **Bouton universel dans la fenêtre contextuelle Safari** : sur n'importe quelle page web contenant une vidéo, ouvrez la fenêtre contextuelle Trackless Links dans Safari et touchez **Image dans l’image** (ou **Quitter l’image dans l’image**).

Sur YouTube, vous pouvez aussi balayer vers l'écran d'accueil ou verrouiller l'appareil pour démarrer l'image dans l'image automatiquement, ou maintenir le doigt sur la vidéo environ une demi-seconde.

---

## Crédibilité des sources

### Qu'est-ce que la crédibilité des sources ?

La crédibilité des sources est un système d'avertissement optionnel qui vous aide à identifier les sites connus pour leur désinformation, leurs fake news ou leurs théories du complot avant d'y perdre votre temps.

Trackless Links s'appuie sur **[CRED-1](https://github.com/aloth/cred-1)**, un jeu de données de recherche ouvert recensant les domaines signalés, issu de travaux académiques sur la désinformation ([article](https://doi.org/10.2139/ssrn.6448466)). Lorsqu'il est activé, Safari peut afficher un bandeau d'avertissement avant ou pendant votre visite sur ces sites.

### La crédibilité des sources est-elle activée par défaut ?

Non. La crédibilité des sources est **désactivée par défaut**.

Vous pouvez l'activer quand vous le souhaitez dans l'onglet **Crédibilité**. La fonction optionnelle **Mises à jour automatiques de CRED-1** est elle aussi désactivée par défaut et doit être activée séparément.

### Comment fonctionnent les mises à jour automatiques de CRED-1 ?

Si vous activez les mises à jour automatiques de CRED-1, Trackless Links vérifie périodiquement la dernière version publiée de CRED-1 et met à jour le jeu de données présent sur votre appareil.

Détails importants :
- Les mises à jour automatiques sont **opt-in**
- L'application embarque toujours un jeu de données CRED-1 prépackagé pour que la crédibilité fonctionne sans téléchargement initial
- Les vérifications et les recherches restent **sur l'appareil** lors d'une navigation normale ; Trackless Links n'envoie pas votre historique
- Vous pouvez désactiver les mises à jour automatiques à tout moment depuis l'onglet **Crédibilité**

## Recherche dans les archives

### Qu'est-ce que la recherche dans les archives ?

Le web n'est pas permanent. Des pages sont supprimées, des articles sont modifiés et des sites entiers disparaissent. La Wayback Machine d'Internet Archive et des services similaires conservent des instantanés du web, créant un véritable historique de ce qui existait à un moment donné.

La recherche dans les archives vous donne un accès instantané à ces versions conservées :

- Retrouvez du contenu supprimé ou voyez à quoi ressemblait une page avant sa modification
- Accédez à des pages quand un site est temporairement indisponible
- Étudiez l'évolution des sites et de leurs propos au fil du temps
- Vérifiez des citations et références qui pourraient avoir été altérées

### Comment chercher dans une archive ?

**Depuis Safari :**
1. Ouvrez le menu de la page dans la barre d’adresse de Safari. Sur Mac, utilisez la barre d’outils de Safari.
2. Sélectionnez **Trackless Links** ou **Trackless Links Pro**.
3. Touchez le service d'archives souhaité (par exemple, Wayback Machine)
4. La page actuelle sera recherchée dans cette archive

**Depuis n'importe quelle application (feuille de partage) :**
1. Partagez un lien depuis n'importe quelle application
2. Touchez **Trackless Links**
3. Touchez **Ouvrir dans Wayback Machine** ou un autre service d'archives activé

### Puis-je ajouter d'autres services d'archives ?

Oui. Vous pouvez ajouter des services personnalisés :

1. Allez dans **Tweaks**, puis **Recherche dans les archives**, puis **Configurer les services**
2. Touchez **+** pour ajouter un service
3. Saisissez le motif d'URL du service d'archives
4. Le service est désormais disponible dans la fenêtre contextuelle

### Faut-il activer « Supprimer les paramètres de requête » ?

Recommandé : Oui. Cette option supprime les codes de suivi et autres paramètres avant la recherche dans les archives, ce qui améliore souvent les correspondances. Désactivez-la uniquement si vous devez chercher une URL avec des paramètres spécifiques intacts.

---

## Raccourcis Siri et bouton Action

### Quels raccourcis Siri sont disponibles ?

Trackless Links inclut cinq actions prêtes à l’emploi dans l’app Raccourcis :

| Action | Ce qu’elle fait |
|--------|------------------|
| **Nettoyer l'URL** | Supprime les paramètres de suivi d’une URL |
| **Vérifier la crédibilité** | Consulte un domaine dans le jeu de données CRED-1 |
| **Nettoyer et vérifier** | Nettoie l’URL et vérifie sa crédibilité en une seule étape |
| **Nettoyer tous les liens** | Nettoie plusieurs URL à la fois |
| **Ouvrir dans l'archive** | Recherche la page actuelle dans un service d’archives web |

Dans Raccourcis, utilisez **Nettoyer tous les liens dans le texte** pour automatiser le nettoyage des liens d’un message. L’action renvoie le texte modifié.

### Comment accéder plus vite à la vérification des liens ou au scanner QR ?

Sur les appareils compatibles sous iOS ou iPadOS 18 ou version ultérieure, ajoutez **Vérifier un lien** ou **Scanner QR sécurisé** au centre de contrôle ou à l’écran verrouillé, ou associez l’une de ces commandes au bouton Action.

### Comment configurer le bouton Action ?

Pour lancer un raccourci sur un iPhone doté du bouton Action :

1. Ouvrez **Réglages → Bouton Action**
2. Faites défiler jusqu’à **Raccourci**
3. Sélectionnez n’importe quelle action Trackless Links (par exemple « Nettoyer l'URL »)
4. Appuyez sur le bouton Action pour la déclencher instantanément

### Puis-je créer des workflows personnalisés avec Raccourcis ?

Oui. Les cinq actions sont disponibles dans l’app Raccourcis d’Apple. Vous pouvez les combiner avec d’autres apps pour créer des automatisations - par exemple, nettoyer une URL puis l’envoyer par Messages, ou nettoyer votre presse-papiers chaque matin.

### Les raccourcis fonctionnent-ils sans ouvrir l’app ?

Un raccourci peut nettoyer une URL en arrière-plan. Les commandes **Vérifier un lien** et **Scanner QR sécurisé** ouvrent l’app pour vous permettre d’examiner le résultat.

---

## Blocage des bannières de cookies et de consentement

### Comment fonctionne le blocage des bannières de cookies ?

Trackless Links adopte une approche en deux couches :

1. **Bloqueur de contenu natif** - Safari masque les bannières au niveau du rendu avant que la page ne finisse de se charger. Aucune surcharge JavaScript.
2. **Alternative JavaScript** - Pour les bannières que le bloqueur de contenu ne détecte pas, un script léger les identifie et les supprime après le chargement.

Cette combinaison couvre des centaines de bannières de cookies et de consentement sur le web.

### Quels sont les trois modes ?

| Mode | Comportement |
|------|-------------|
| **Off** | Aucune intervention sur les bannières de cookies |
| **Masquer uniquement** | Masque visuellement les bannières sans cliquer sur quoi que ce soit |
| **Refus automatique** | Clique automatiquement sur « Tout refuser » ou « Essentiels uniquement », puis masque les bannières restantes |

### Cela ralentit-il le chargement des pages ?

Non. Le bloqueur de contenu natif agit au niveau du rendu de Safari - il est plus rapide que les solutions basées sur JavaScript car les bannières sont masquées avant d’apparaître. Aucune pénalité de performance.

### Une bannière de cookies n’est pas bloquée. Que puis-je faire ?

Certaines bannières ont des implémentations inhabituelles. Vous pouvez :

- Vérifier que la gestion des bannières est **activée** (consultez l’onglet Tweaks)
- Passer en mode **Refus automatique** si vous utilisez « Masquer uniquement »
- Signaler le site sur GitHub - nous mettons régulièrement à jour les règles de blocage

### Est-ce la même chose que le blocage « Expérimental » des versions antérieures ?

Cette fonctionnalité était labellisée « Expérimental » dans les versions antérieures. Elle a depuis été considérablement améliorée avec un moteur de bloqueur de contenu natif et constitue désormais une fonctionnalité stable et entièrement prise en charge.

---

## Sécurité des liens et codes QR sécurisés

### Comment vérifier un lien sans l’ouvrir ?

Sur iPhone ou iPad, ouvrez **Aperçu** → **Vérifier un lien**. Copiez une adresse web, un message contenant des liens ou une image avec un code QR, puis touchez **Coller et vérifier**. Examinez l’adresse avant de décider de l’ouvrir.

Le nettoyage des liens et la détection des signes d’hameçonnage se font sur votre appareil. Sur iPhone et iPad, **Vérifier un lien** ne lit le presse-papiers que lorsque vous choisissez de coller du contenu.

### Comment conserver un paramètre pour un seul lien ?

Sur iPhone et iPad, comparez le lien d’origine au lien nettoyé. Ouvrez **Détails du lien** pour voir les paramètres supprimés et ceux conservés, comme le point de départ d’une vidéo. Touchez **Garder cette fois** à côté d’un paramètre supprimé pour le rétablir uniquement pour ce lien sans modifier vos filtres.

### Puis-je nettoyer plusieurs liens sans réécrire mon message ?

Oui. Sur iPhone ou iPad, collez le message entier dans **Vérifier un lien**. Examinez chaque lien séparément, puis touchez **Copier le texte**. Le reste du texte et les sauts de ligne sont conservés.

### Comment fonctionne la vérification de sécurité des liens sur l'appareil ?

Chaque fois que vous inspectez un lien dans la feuille de partage, scannez un code QR ou testez une URL dans Trackless Links (sur iPhone, iPad ou Mac), l'application analyse automatiquement la destination directement sur votre appareil pour détecter les signaux courants de phishing :

- **Usurpation de marque** sur des domaines sans lien
- **Domaines imitateurs trompeurs / Punycode** (`xn--...`), tout en autorisant avec précision les véritables adresses web internationales
- **URL avec adresse IP directe** au lieu d'un nom de domaine normal
- **Ruses de préfixe de connexion** (`https://trusted.com@evil.example`)
- **Domaines de premier niveau suspects** fréquemment utilisés dans des campagnes de phishing
- **Connexions HTTP non chiffrées**

Une alerte signale des indices d’hameçonnage. L’absence d’alerte ne garantit pas qu’un lien est sûr. La vérification est locale. Pour un lien court isolé, **Résoudre** interroge le service de raccourcissement sans cookies. Les liens courts d’un message ne font pas l’objet de cette requête.

### Comment scanner un code QR ou une capture d'écran en toute sécurité ?

Pour éviter le phishing par QR (« quishing »), Trackless Links vous permet d'inspecter n'importe quel code QR avant que Safari ne l'ouvre :

1. **Caméra (iPhone et iPad) :** Ouvrez **Aperçu** et touchez **Scanner QR sécurisé** pour scanner directement un code QR
2. **Photos ou captures d'écran (iPhone et iPad) :** Touchez **Partager** sur n'importe quelle photo ou capture contenant un code QR et choisissez **Trackless Links**
3. **Mac (Trackless Links Pro) :** Déposez ou ouvrez une capture d'écran de code QR directement depuis **Aperçu**

Trackless Links décode le code QR sur l'appareil, affiche la vraie destination, lance la vérification de sécurité des liens, vous permet de résoudre les liens courts en un appui et supprime les paramètres de suivi avant que vous ne choisissiez **Nettoyer et copier** ou **Nettoyer et ouvrir dans Safari**.

### Comment partager un lien sous forme de code QR propre ?

Lorsque vous partagez un lien depuis n'importe quelle application sur iPhone, iPad ou Mac (Trackless Links Pro), ouvrez la feuille de partage, choisissez **Trackless Links** et sélectionnez **Partager en QR propre**. Sur Mac, vous pouvez aussi créer des codes QR propres directement depuis **Aperçu**. Trackless Links génère localement sur votre appareil un code QR statique sans traqueurs que vous pouvez afficher ou copier comme image en un appui.

---

## Intégration à la feuille de partage

### Comment utiliser la feuille de partage pour nettoyer des liens ?

Quand vous partagez des liens depuis d'autres applications, les paramètres de suivi voyagent avec eux. L'extension feuille de partage vous permet de nettoyer les liens avant de les partager :

1. Dans n'importe quelle application (Safari, Reddit, X, etc.), touchez le bouton **Partager**
2. Touchez **Trackless Links** (ou **Trackless Links Pro**) dans la rangée d'apps. S'il n'apparaît pas, touchez **Plus** et activez-le
3. Touchez **Nettoyer et copier** pour copier le lien nettoyé dans le presse-papiers, ou **Nettoyer et ouvrir dans Safari** pour l'ouvrir sans traqueurs

Au-dessus des boutons, une ligne indique ce que Trackless Links a trouvé : les traqueurs qu'il supprime, que le lien est déjà propre, ou qu'un lien court comme t.co ou bit.ly masque sa destination. Si le lien ne contient qu'un identifiant de partage et que **Supprimer les identifiants de partage** est désactivé, la ligne l'indique aussi. Pour les liens courts, voir **Trackless Links peut-il montrer où mène un lien court ?**

Si vous partagez un texte contenant plusieurs liens, comme un message ou une note, touchez **Nettoyer et copier le texte**. Tous les liens sont nettoyés et le texte reste exactement tel quel.

Vous pouvez maintenant partager un lien propre qui ne révèle pas où vous l'avez trouvé et ne traque pas tous ceux qui cliqueront dessus. Si **Supprimer les identifiants de partage** est activé, les identifiants comme `si` ou `igsh` disparaissent aussi.

L'extension de partage est disponible sur iPhone, iPad et Mac (avec Trackless Links Pro, directement depuis Mail, Messages, Notes et d'autres apps Mac). Sur Mac, activez-la si nécessaire dans **Réglages Système → Ouverture et extensions → Partage**.

### Trackless Links peut-il montrer où mène un lien court ?

Oui, dans la feuille de partage sur iPhone, iPad et Mac, ainsi qu'à la demande dans l'Inspecteur de liens sur Mac (Trackless Links Pro). Partagez un lien t.co, bit.ly, TikTok (vm.tiktok.com) ou Reddit avec Trackless Links et touchez **Résoudre**. Trackless Links demande une seule fois au raccourcisseur où mène le lien, sans cookies, et affiche la destination sans traqueurs. Le site de destination n'est contacté que lorsque vous l'ouvrez. **Nettoyer et copier** et **Nettoyer et ouvrir dans Safari** utilisent ensuite la destination.

Sans connexion, le lien court reste tel quel et vous pouvez toucher **Réessayer**.

Après la première fois, Trackless Links vous demande s'il doit résoudre automatiquement les liens courts. Vous pouvez modifier ce choix plus tard dans **Réglages** → **Confidentialité et nettoyage** → **Liens courts**. Cela ne s'applique qu'à la feuille de partage et à Raccourcis.

L'extension Safari ne résout jamais les liens courts. Interroger à l'avance tous les liens courts d'une page informerait le raccourcisseur de liens que vous n'ouvrez jamais.

### Puis-je partager vers des archives depuis d'autres applications ?

Oui. Utilisez la même feuille de partage :

1. Touchez **Partager** sur n'importe quel lien
2. Touchez **Trackless Links**
3. Sous **Ou ouvrir dans**, touchez **Ouvrir dans Wayback Machine** ou un autre service d'archives activé
4. Safari s'ouvrira avec les résultats de l'archive pour ce lien

---

## Synchronisation iCloud

### Comment fonctionne la synchronisation iCloud ?

Vos réglages de confidentialité voyagent avec vous. Lorsque vous activez la synchronisation iCloud, votre configuration est synchronisée automatiquement entre iPhone, iPad et Mac via votre compte iCloud personnel :

- **Filtres** (paramètres de suivi)
- **Redirections** (règles personnalisées et état d'activation)
- **Tweaks** (tous les réglages)
- **Services d'archives** (ceux que vous avez configurés)

Les statistiques de confidentialité (comme le nombre de traqueurs bloqués) restent propres à chaque appareil et ne sont pas synchronisées. Les sites en pause restent eux aussi sur l'appareil où vous les avez mis en pause.

### Faut-il activer la synchronisation iCloud ?

Elle est facultative. La synchronisation iCloud est désactivée par défaut. Pour l'activer :

1. Allez dans **Réglages** dans l'application
2. Trouvez **Synchronisation iCloud**
3. Activez-la

Vos réglages se synchroniseront alors entre tous les appareils connectés au même compte iCloud.

### Mes modifications ne se synchronisent pas entre mes appareils. Que se passe-t-il ?

Vérifiez ceci :

- La synchronisation iCloud est-elle **activée** sur les deux appareils ?
- Les deux appareils sont-ils connectés au **même compte iCloud** ?
- iCloud Drive est-il activé dans les **Réglages Système** (Mac) ou les **Réglages** (iOS) ?
- Les deux appareils sont-ils connectés à internet ?
- Essayez de forcer la fermeture puis de rouvrir l'application

Si la synchronisation ne fonctionne toujours pas, essayez de la désactiver puis de la réactiver.

### Puis-je utiliser Trackless Links sans iCloud ?

Oui. La synchronisation iCloud est entièrement facultative. L'application fonctionne parfaitement en stockant tous les réglages localement sur chaque appareil.

---

## Astuces

### Comment voir quels paramètres de suivi ont été supprimés ?

Consultez les **Statistiques** sur le tableau de bord principal. Elles affichent :
- Le total d'URL nettoyées
- Les redirections appliquées

Quand vous partagez un lien avec Trackless Links, la ligne au-dessus des boutons indique les traqueurs qui seront supprimés.

Dans Safari sur iPhone ou iPad, ouvrez le menu de Trackless Links pour voir combien de paramètres correspondent à vos filtres. Si le lien a changé, touchez **Copier le lien nettoyé** pour copier le résultat.

### Puis-je exporter mes réglages ?

Vos réglages restent sur votre appareil sauf si vous activez la synchronisation via votre compte iCloud personnel.

### Trackless Links ralentit-il la navigation ?

Non. L'extension est extrêmement légère et traite les URL en quelques millisecondes avant la fin du chargement des pages. Vous ne remarquerez aucun impact sur les performances.

### Puis-je utiliser Trackless Links avec d'autres extensions Safari ?

Oui. Trackless Links est conçue pour cohabiter avec d'autres extensions. En cas de conflits, essayez d'ajuster l'ordre d'exécution dans les réglages d'extensions de Safari.

### Quelle est la différence entre Trackless Links et Trackless Links Pro ?

| Fonctionnalité | Trackless Links | Trackless Links Pro |
|----------------|----------------|---------------------|
| iPhone et iPad | Oui | Oui |
| Application Mac | Non | Oui |
| Synchronisation iCloud | Oui | Oui |
| Tarif | Achat unique (iOS uniquement) | Achat universel (toutes plateformes) |

Trackless Links Pro est un achat universel. Achetez-la une seule fois et utilisez-la sur iPhone, iPad et Mac.

---

## Dépannage

### Je ne trouve pas l'extension dans Safari

Vérifiez que :
- Vous avez installé l'application depuis l'App Store
- Vous avez ouvert l'application au moins une fois
- Vous recherchez l’extension qui porte le nom de l’app installée : **Trackless Links** ou **Trackless Links Pro**

### Les liens ne sont pas nettoyés

Vérifiez :
- L'extension est-elle **activée** dans Safari ?
- Avez-vous accordé les autorisations nécessaires ?
- Y a-t-il des filtres **activés** dans l'onglet Filtres ?
- Trackless Links est-il en pause sur ce site ? Ouvrez Trackless Links dans Safari et touchez **Reprendre sur ce site**, ou, dans les paramètres de l'app, touchez **Reprendre** sous **Sites en pause**

### Ma redirection personnalisée ne fonctionne pas

- Revérifiez la syntaxe du motif (commencez par une correspondance exacte)
- Assurez-vous que la règle est **activée**
- Vérifiez qu'aucune autre règle ne correspond avant (l'ordre des règles est important)

### Un site web ne fonctionne pas correctement avec Trackless Links

Mettez Trackless Links en pause sur ce site :

1. Ouvrez le site dans Safari
2. Ouvrez le menu de la page dans la barre d’adresse de Safari. Sur Mac, utilisez la barre d’outils de Safari. Sélectionnez **Trackless Links** ou **Trackless Links Pro**.
3. Touchez **Mettre en pause sur ce site**. La page se recharge

Sur un site en pause, Trackless Links ne nettoie pas les liens, n'applique aucun réglage et ne masque aucune bannière. La pause couvre aussi les sous-domaines du site. Pour l'annuler, touchez **Reprendre sur ce site** au même endroit, ou, dans les paramètres de l'app, touchez **Reprendre** sous **Sites en pause**.

Les sites en pause sont conservés sur chaque appareil et ne sont pas synchronisés via iCloud. L'avertissement de crédibilité de la source s'affiche toujours sur les sites en pause, car il avertit seulement et ne modifie pas la page.

Si vous savez quel réglage pose problème, vous pouvez aussi désactiver uniquement ce réglage dans l'onglet **Réglages**.
