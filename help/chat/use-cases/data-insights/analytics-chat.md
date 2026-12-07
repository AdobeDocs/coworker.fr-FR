---
title: Prise en main de l’analyse des données avec le chat des collègues
description: Configurez le Module de conversation Adobe CX Enterprise Coworker pour analyser les données de Customer Journey Analytics ou d’Adobe Analytics, puis suivez un exemple qui montre le taux de retour des clients.
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: ecab23a3f926ad159a9f02e65e37b3cdcf8dcb23
workflow-type: tm+mt
source-wordcount: '2208'
ht-degree: 4%
---
# Commencer à analyser les données avec le chat des collègues

Configurez le Module de conversation Adobe CX Enterprise Coworker pour analyser vos vues de données Customer Journey Analytics ou suites de rapports Adobe Analytics, puis suivez un exemple pratique. Pour une présentation de ce que vous pouvez faire avec le Chat Coworker, y compris les cas d’utilisation, les compétences et les bonnes pratiques, voir [Analyse des données avec le Chat Coworker](/help/chat/use-cases/data-insights/analytics-overview.md). Pour utiliser plutôt Coworker dans un panneau de conversation dans Customer Journey Analytics Analysis Workspace, consultez [Utiliser l’expérience intégrée au produit pour Coworker](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/coworker) dans le guide de Customer Journey Analytics.

Avant de commencer, découvrez l’interface et les options de personnalisation de la conversation avec un collègue, puis assurez-vous que ce dernier est connecté à Customer Journey Analytics ou Adobe Analytics et aux vues de données ou suites de rapports appropriées.

## Avant de commencer

### Accès aux données et autorisations

La discussion avec les collègues hérite des autorisations de Customer Journey Analytics ou d’Adobe Analytics. Vous pouvez accéder uniquement aux vues de données, suites de rapports, dimensions, mesures et segments disponibles dans Analysis Workspace.

### Options d’interface et de configuration

Avant d’utiliser la discussion avec des collègues avec vos données Customer Journey Analytics ou Adobe Analytics, apprenez à vous connecter et à gérer les options de configuration pour les fonctionnalités suivantes :

* Entrées de conversation
* Conversations
* Places de marché
* Serveurs d’intégration
* Mémoire
* Plug-ins
* Compétences
* Et en plus

Pour plus d&#39;informations, consultez le [Guide de l&#39;interface utilisateur de conversation de collègues](/help/chat/ui-guide.md).

## Vérification des intégrations Analytics

La discussion avec les collègues se connecte à Customer Journey Analytics et Adobe Analytics par le biais d’intégrations. Avant de commencer, assurez-vous que l’intégration de votre produit est connectée.

1. Dans Coworker, sélectionnez [!UICONTROL **Personnalisations**] dans le rail de gauche.

1. Select l’onglet [!UICONTROL **Intégrations**], puis assurez-vous que [!UICONTROL **cja-mcp**] et [!UICONTROL **aa-mcp**] sont disponibles dans votre liste de serveurs connectés.

   Utilisez le champ de recherche pour filtrer rapidement la liste des intégrations disponibles.

   ![Onglet Intégrations de la page Personnalisations, filtré pour afficher aa-mcp](assets/coworker-mcp-aa.png)

1. (Conditionnel) Si l’intégration n’est pas répertoriée, sélectionnez [!UICONTROL **Ajouter un serveur**] pour l’ajouter.

   Pour plus d&#39;informations, voir [Connexion d&#39;un serveur](/help/chat/ui-guide.md#server) dans le guide de prise en main.

## Se connecter à la vue de données ou à la suite de rapports appropriée

Une vue de données est un conteneur dans Customer Journey Analytics qui détermine la manière dont les données sont interprétées. Une suite de rapports est un conteneur d’Adobe Analytics qui contient les données collectées sur vos sites et applications.

Vous pouvez avoir accès à différentes vues de données dans Customer Journey Analytics ou suites de rapports dans Adobe Analytics. Chaque peut contenir différentes dimensions et mesures que Coworker peut utiliser lors de l’analyse des données.

### Choix des vues de données ou des suites de rapports à utiliser

Indiquez à votre collègue les types de questions auxquelles vous souhaitez obtenir une réponse et demandez-lui quelles vues de données ou suites de rapports auxquelles vous avez accès et qui fournissent ces informations. Vous pouvez également [enregistrer les paramètres de rapport par défaut en mémoire](#add-a-data-view-or-report-suite-preference-in-memory).

**Vous :**

>[!BEGINSHADEBOX]

J&#39;aimerais savoir où les clients décrochent sur le parcours des clients. À quelles vues de données dans Customer Journey Analytics ai-je accès pour pouvoir répondre à cette question ?

>[!ENDSHADEBOX]

**Réponse de conversation de collègues :**

>[!BEGINSHADEBOX]

Vous avez accès à trois vues de données. La vue de données `Customer lifecycle` contient les dimensions et mesures suivantes, qui seraient les mieux adaptées pour répondre à votre question.

>[!ENDSHADEBOX]

**Vous :**

>[!BEGINSHADEBOX]

Très bien, utilisons cette vue de données.

>[!ENDSHADEBOX]

**Réponse de conversation de collègues :**

>[!BEGINSHADEBOX]

D&#39;accord, j&#39;utiliserai la vue de données `Customer lifecycle` pour répondre aux questions futures de cette session de conversation.

>[!ENDSHADEBOX]

### Enregistrer les paramètres de reporting par défaut {#add-a-data-view-or-report-suite-preference-in-memory}

Demandez explicitement au Chat des collègues de se souvenir de votre vue de données ou suite de rapports par défaut. Par exemple, rappelez-vous que votre vue de données par défaut est `Customer lifecycle`.

Vous pouvez également demander des préférences pour les jeux de données, les dimensions et les filtres. Le collaborateur évalue si chaque préférence demandée est valide.

Consultez la carte de confirmation ou la notification dans le chat lorsque un collègue enregistre la préférence. Mon collègue applique la valeur par défaut enregistrée lorsque cela est pertinent dans les conversations ultérieures.

Une préférence enregistrée n’accorde pas l’accès aux données et ne définit pas de mesures. Pour connaître les préférences et exclusions prises en charge, consultez [Mémoire dans Coworker](/help/customizations/memory/what-is-memory.md).

## Exemple : Rechercher l’endroit où les clients repartent

Vous pouvez demander à Coworker Chat d’utiliser vos données pour analyser n’importe quelle question commerciale.

Par exemple, en tant que responsable marketing, marchandiseur ou responsable de croissance, vous pouvez vouloir comprendre où les clients abandonnent le chemin de l’achat, pourquoi ils l’ont fait et ce qui peut être fait pour augmenter les taux de conversion.

>[!NOTE]
>
>Les figures ci-dessous sont des exemples de données pour un retailer fictif, [!DNL TechPulse Electronics], utilisé pour montrer la forme de la conversation.

### Les types de questions que vous pouvez poser

Vous n’avez pas besoin de savoir ce qu’est une « visualisation des abandons » ou quelle mesure est utilisée dans quel emplacement. Décrivez plutôt le résultat qui vous tient à cœur en langage clair :

* « Où perdons-nous des gens sur le chemin de l&#39;achat ? »
* « Quel est mon funnel de conversion complet, de la consultation du produit au passage en caisse ? »
* « Quels canaux marketing présentent le plus de fuites entre le panier et l’achat ? »
* « L’abandon de panier est-il pire sur mobile ou poste de travail ? »
* « Les utilisateurs des réseaux sociaux payants se convertissent-ils différemment des utilisateurs des e-mails ? »

### La conversation

#### &#x200B;1. Commencez par la question commerciale

**Vous :**

>[!BEGINSHADEBOX]

Où perdons-nous des gens sur le chemin de l&#39;achat ?

>[!ENDSHADEBOX]

**Réponse de conversation de collègues :**

Notez que le Module de conversation des collègues sélectionne la visualisation appropriée, séquence les points de contact et ajoute même les étapes suivantes recommandées.

>[!BEGINSHADEBOX]

![Tableau Funnel présentant le nombre de sessions, les taux de conversion et le taux de déperdition à chaque étape entre les sessions et l’achat](../../assets/coworker-funnel-response.png)

Voici une question funnel : laissez-moi exécuter le funnel de conversion pour voir où se produit le déchargement sur le chemin d’accès à l’achat.

C&#39;est là que vous perdez des gens :

| Étape funnel | Nombre | Conversion en suivant | Abandon |
| --- | --- | --- | --- |
| Sessions | 137,476 | 45,0 % d’entre eux consultent un produit | 55 % quittent sans parcourir les produits |
| Consultations de produit | 61,845 | 55,0 % ajouter au panier | 45 % de navigation sans ajout |
| Ajouts au panier | 34,045 | Achat de 16,4 % | 83,6 % abandonnent le panier |
| Achats | 5,582 | — | — |

**Le plus gros résultat : acheter un panier est votre plus grande fuite**

28 463 personnes ajoutent des articles à leur panier, mais ne terminent jamais l’achat. Il s&#39;agit d&#39;un taux de décrochage de 83,6 % du panier à l&#39;achat, soit de loin le point de défaillance le plus important.

**Ce que cela vous apprend sur les priorités :**

| Priorité | Problème | Échelle des opportunités |
| --- | --- | --- |
| #1 | Abandon de panier à l’achat (baisse de 83,6 %) | 28 463 acheteurs perdus |
| #2 | Session pour consulter le produit (55 % ne parcourent jamais) | 75 631 sessions sans engagement produit |
| #3 | Consultations de produits du panier (45 % sans ajout) | 27 800 intéressés mais non engagés |

**Étapes suivantes recommandées :**

1. Ventilez les abandons de panier par canal marketing : certains canaux génèrent-ils un trafic de faible intention qui s’ajoute au panier mais n’achète jamais ?
1. Examiner l’abandon de panier par type d’appareil : le passage en caisse mobile détruit-il les conversions ?
1. Identifier les produits les plus abandonnés : problème de prix ? Surprise d&#39;expédition ?

**Dans lequel de ces éléments souhaiteriez-vous que je creuse ensuite ?** La répartition des canaux vous indiquerait directement quelles actions marketing vous amènent « quasi-acheteurs » par rapport aux acheteurs réels.

>[!ENDSHADEBOX]

#### &#x200B;2. Forer dans la fuite

**Vous :**

>[!BEGINSHADEBOX]

D’accord, répartissons par canal marketing

>[!ENDSHADEBOX]

**Réponse de conversation de collègues :**

>[!BEGINSHADEBOX]

![Tableau Funnel affichant les taux de conversion et de déperdition répartis par canal marketing](../../assets/coworker-funnel-response2.png)

Il existe une dimension **Canal marketing** personnalisée. Permettez-moi d’extraire le funnel par cela, puis de calculer les taux de conversion par canal et d’identifier où chaque canal fuit.

**Le verdict : la fuite n&#39;est pas spécifique à un canal**

C&#39;est une découverte très révélatrice. Voici la répartition funnel par canal :

| Canal | Sessions | À la vue du produit | Ajouter au panier | À acheter | Conversion globale | Chiffre d’affaires/session |
| --- | --- | --- | --- | --- | --- | --- |
| Recherche payante | 43,958 | 45.1% | 54.6% | 16.6% | 4.09% | $499.58 |
| Recherche organique | 31,492 | 44.9% | 54.9% | 16.9% | 4.17% | $494.76 |
| Direct | 25,245 | 43.6% | 55.4% | 15.8% | 3.82% | $497.29 |
| E-mail | 17,586 | 45.3% | 55.4% | 16.2% | 4.07% | $501.13 |
| Rémunération sociale | 12,684 | 45.4% | 55.7% | 16.0% | 4.03% | $512.17 |
| Affichage | 6,511 | 45.3% | 55.7% | 16.2% | 4.09% | $501.45 |

**Points clés à retenir :**

1. Le taux de chute du panier à l’achat est uniformément mauvais sur tous les canaux (83 à 84 %). Cela signifie que le problème n&#39;est pas lié à la qualité du trafic - chaque canal convertit les utilisateurs en panier à des taux similaires. La fuite se trouve dans votre expérience de passage en caisse elle-même, pas dans votre marketing.
1. Aucun canal n’est significativement meilleur ou pire lors de la conversion. Les taux de conversion globaux se regroupent étroitement entre 3,8 % et 4,2 %, et le chiffre d’affaires par session est presque identique (495 à 512 $).
1. Là où l’impact sur le volume est le plus important : le référencement payant perd le plus de monde en termes absolus (9 015 abandons de panier), suivi du référencement organique (6 449 perdus). Il s’agit des opportunités les plus importantes en termes de valeur monétaire, car elles génèrent le plus de trafic.

**Ce que cela vous indique stratégiquement**

Les canaux marketing font leur travail : ils attirent tous les utilisateurs et les ajoutent au panier à des taux similaires. Le problème se situe en aval du marketing : votre caisse et votre flux de paiement sont là où l&#39;argent fuit.

**Prochaines investigations recommandées :**

1. Ventilez les abandons de panier mobile par catégorie de produits — est-ce pire pour les articles à prix élevé (qui suggèrent des problèmes de fiducie de paiement mobile) ?
1. Identifiez les canaux marketing qui génèrent le trafic mobile le plus important. Dépensez-vous des dollars de médias achetés pour envoyer des utilisateurs vers un funnel mobile endommagé ?
1. Vérifier s’il y a un signal de section de page ou de site — Peut-on voir quelles pages de passage en caisse les utilisateurs mobiles consultent en dernier avant d’abandonner ?

**Quel angle voulez-vous explorer ensuite ?**

>[!ENDSHADEBOX]

#### &#x200B;3. Poursuivre l’enquête

**Vous :**

>[!BEGINSHADEBOX]

Intéressant. Essayons de ventiler par type d’appareil.

>[!ENDSHADEBOX]

**Réponse de conversation de collègues :**

>[!BEGINSHADEBOX]

![Tableau Funnel affichant les taux de conversion et de déperdition répartis par type d’appareil](../../assets/coworker-funnel-response3.png)

**Trouvé : passage en caisse mobile rompu**

Le funnel est identique sur tous les appareils jusqu’au passage en caisse, puis le mobile tombe dans le précipice :

| Appareil | Sessions | À la vue du produit | Ajouter au panier | À acheter | Conversion globale |
| --- | --- | --- | --- | --- | --- |
| Bureau | 70,172 | 44.9% | 54.8% | 23.2% | 5.70% |
| Tablette | 13,855 | 44.7% | 55.6% | 14.3% | 3.56% |
| Mobile | 53,449 | 44.9% | 55.3% | 8.1% | 2.02% |

**Le pistolet fumant**

| Mesure | Bureau | Mobile | Écart |
| --- | --- | --- | --- |
| Taux panier à achat | 23.2% | 8.1% | 15 points de pourcentage |
| Le mobile est | — | 2,8 fois moins | — |
| Chariots abandonnés | 13,274 | 12,178 | Presque le même volume absolu |

L’expérience de navigation et d’ajout au panier est correcte sur mobile (taux de navigation identique de ~45 %, taux d’ajout au panier de ~55 %). Les gens sont tout aussi intéressés et engagés. Cependant, un élément du flux de passage en caisse mobile tue les conversions.

**L’opportunité de chiffre d’affaires**

Si le passage en caisse mobile était converti au même taux que le poste de travail, vous gagneriez environ 1 991 achats supplémentaires, soit une augmentation de 35 % du volume total d’achats résultant de la correction d’une expérience.

**Que se passe-t-il probablement** ?

Le modèle de données (engagement égal, passage en caisse catastrophique) est un signal classique pour :

* friction du formulaire de paiement sur de petits écrans (problèmes de remplissage automatique, mise en page du formulaire)
* Coûts inattendus révélés au passage en caisse (frais d&#39;expédition, taxes) provoquant un choc autocollant
* Passage en caisse des invités non disponible pour un mur de connexion sur mobile
* Problèmes de chargement de page ou de délai d’expiration lors du traitement des paiements sur mobile

**Étapes suivantes recommandées :**

1. Ventilez les abandons de panier mobile par catégorie de produits — est-ce pire pour les articles à prix élevé (qui suggèrent des problèmes de fiducie de paiement mobile) ?
1. Identifiez les canaux marketing qui génèrent le trafic mobile le plus important. Dépensez-vous des dollars de médias achetés pour envoyer des utilisateurs vers un funnel mobile endommagé ?
1. Vérifiez si la conversion de passage en caisse de la campagne « Holiday_flash_sale » est meilleure : les campagnes pilotées par l’urgence peuvent surmonter le conflit de passage en caisse.

**Quels éléments souhaitez-vous explorer ou s&#39;agit-il de preuves suffisantes à présenter à votre équipe d&#39;expérience utilisateur et de passage en caisse ?**

>[!ENDSHADEBOX]

#### &#x200B;4. Transformez-la en décision

**Vous :**

>[!BEGINSHADEBOX]

Alors que dois-je faire ?

>[!ENDSHADEBOX]

**Réponse de conversation de collègues :**

>[!BEGINSHADEBOX]

D&#39;après ce que montrent les données, voici ce sur quoi je me concentrerais :

* **Corrigez le passage en caisse mobile, ce n&#39;est pas un problème de canal.** Chaque canal convertit les utilisateurs en panier à un taux similaire et sain, de sorte que les dépenses publicitaires fonctionnent à tous les niveaux. Le chiffre d’affaires est perdu spécifiquement dans le flux de passage en caisse mobile, où se trouve le correctif.
* **Commencez par le paiement et la friction de formulaire.** Il s’agit des raisons les plus courantes pour lesquelles les acheteurs mobiles à forte intention abandonnent un panier. Offrir des options de porte-monnaie mobile et raccourcir le formulaire sont généralement les gains les plus rapides.
* **Vérifier à nouveau après le correctif.** Une fois que le passage en caisse a changé d’expédition, vérifiez si le taux de panier à l’achat de Mobile évolue vers le taux de poste de travail de 23,2 %.

Voulez-vous que j&#39;enregistre ceci en tant que projet afin que vous puissiez le suivre, ou définir une alerte si le panier mobile tombe en dessous d&#39;un seuil ?

>[!ENDSHADEBOX]

### Ce qui est arrivé

Dans quatre questions en langage clair, Coworker nous a aidés :

* Créez un funnel de conversion à plusieurs étapes et signalez la fuite la plus importante, du panier à l’achat
* Excluez le canal marketing comme cause : chaque canal a fuité à un taux presque identique
* Isolez le vrai problème au passage en caisse mobile et quantifiez le correctif à un effet élévateur de 35 % dans les achats
* Partez avec un correctif spécifique à prioriser : le paiement mobile et la friction de formulaire. Il est comparé au taux de conversion de 23,2 % des ordinateurs de bureau

## Ouverture d’une visualisation dans Analysis Workspace

Une fois que Coworker a créé une visualisation, vous pouvez l’ouvrir dans Analysis Workspace pour une analyse plus approfondie et un contrôle granulaire. La visualisation s’ouvre dans un nouveau projet Analysis Workspace dans Customer Journey Analytics ou Adobe Analytics, selon la source des données.

Pour ouvrir une visualisation dans un nouveau projet Analysis Workspace :

1. En regard de toute visualisation créée dans Coworker, sélectionnez l’une des options suivantes :

   * [!UICONTROL **Analyser dans CJA**] pour une visualisation basée sur une vue de données Customer Journey Analytics
   * [!UICONTROL **Analyser dans Analysis Workspace**] pour une visualisation basée sur une suite de rapports Adobe Analytics

1. Une fois la visualisation ouverte dans Analysis Workspace, vous pouvez utiliser l’interface de navigateur par glisser-déposer pour apporter des modifications, concevoir plus précisément votre analyse, etc. Dans Customer Journey Analytics, vous pouvez également créer une audience.

1. (Facultatif) Partagez votre projet Workspace avec toute personne de votre choix.

   Pour plus d’informations sur Analysis Workspace, consultez [Présentation d’Analysis Workspace](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/home) dans la documentation de Customer Journey Analytics ou [Présentation d’Analysis Workspace](https://experienceleague.adobe.com/en/docs/analytics/analyze/analysis-workspace/home) dans la documentation d’Adobe Analytics.

## Étapes suivantes

Pour d&#39;autres cas d&#39;utilisation, les compétences utilisées par Coworker Chat pour analyser vos données et les bonnes pratiques pour écrire des invites, consultez [Analyser les données avec Coworker Chat](/help/chat/use-cases/data-insights/analytics-overview.md).
