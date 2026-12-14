---
title: Connecteur Externe Genie One De Databricks
description: Découvrez comment configurer le connecteur externe Genie One de Databricks dans CX Enterprise Coworker avec la connexion OAuth par personne et les portées requises pour l’accès aux données.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="Ce connecteur est en version bêta."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 2%
---

# Connecteur externe Databricks Genie One {#databricks-genie}

Utilisez le connecteur externe [!DNL Databricks Genie One] pour poser des questions sur vos données [!DNL Databricks] en langage clair dans Adobe CX Enterprise Coworker. [!DNL Genie One] écrit le code SQL et renvoie les réponses dans le chat. Le connecteur relie Coworker au serveur MCP (Model Context Protocol) [!DNL Genie One] dans votre espace de travail [!DNL Databricks].

>[!AVAILABILITY]
>
>Le connecteur externe [!DNL Databricks Genie One] est en version bêta. La documentation et les fonctionnalités peuvent changer.

## Configuration du connecteur {#connector-configuration}

Le processus de configuration du connecteur comprend deux parties distinctes :

* **Configuration de l’organisation :** un administrateur connecte Coworker à un espace de travail [!DNL Databricks] et configure la connexion à l’application OAuth.
* **Accès des membres :** Chaque membre se connecte avec sa propre identité [!DNL Databricks]. L’accès suit les autorisations de cette personne.

Chaque personne se connecte avec son propre compte. Le connecteur utilise l’autorisation UU2M (user-to-machine) OAuth. La connexion principale au service d’organisation n’est pas prise en charge.

Coworker n’accorde pas d’autorisations supplémentaires de [!DNL Databricks]. [!DNL Databricks] applique les autorisations [!DNL Unity Catalog] sur chaque demande en utilisant l&#39;identité de la personne connectée.

## Conditions préalables {#prerequisites}

Ce connecteur fonctionne avec [!DNL Databricks Genie One]. Il ne prend pas en charge les URL MCP d&#39;espace héritées [!DNL Genie]. Pour connecter un autre serveur MCP [!DNL Databricks], tel qu&#39;un serveur [!DNL Databricks SQL], ajoutez-le séparément en tant qu&#39;intégration.

Avant de commencer, vérifiez que vous disposez des éléments suivants :

* **Pour la configuration de l&#39;organisation :** Un compte avec l&#39;autorisation de gérer les connecteurs d&#39;organisation dans Coworker.
* **Pour l’espace de travail [!DNL Databricks] :** nom d’hôte d’un espace de travail où [!DNL Genie One] est disponible. Vous avez également besoin de l’identifiant de l’espace de travail lors de la connexion par une URL régionale personnalisée ou héritée.
* **Pour la connexion par personne :** une connexion à l’application OAuth [!DNL Databricks] et son identifiant client. Vous avez également besoin d&#39;un administrateur [!DNL Databricks] qui peut enregistrer l&#39;URL de redirection de Coworker.
* **Pour les portées OAuth :** la portée `ai-gateway` pour l’accès [!DNL Genie One] et `offline_access` pour les jetons d’actualisation.
* **Pour l&#39;accès [!DNL Databricks] :** Workspace, [!DNL Genie] et les autorisations de données pour chaque membre. Un collègue n’accorde pas ces autorisations.

>[!IMPORTANT]
>
>Ne partagez jamais de secrets clients, de jetons d’accès ou d’autres informations d’identification dans des captures d’écran, des conversations ou des tickets d’assistance.

Pour obtenir des instructions, consultez la documentation [!DNL Databricks] suivante :

* [Génie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [Activer ou désactiver les applications OAuth de partenaire](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [Autoriser l’accès des utilisateurs aux briques de données avec OAuth](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## Configuration du connecteur pour votre organisation {#configure-organization}

Les administrateurs rendent le connecteur [!DNL Databricks Genie One] disponible pour tous les membres de l’organisation. Les modifications apportées à la page d’organisation s’appliquent à tous les utilisateurs de votre organisation. Seul un administrateur d’organisation peut ajouter cette connexion. Les membres ne peuvent pas le configurer depuis la vue **[!UICONTROL Utilisateur]**.

1. Ouvrez **[!UICONTROL Personnalisations]**, sélectionnez **[!UICONTROL Org]**, puis **[!UICONTROL Connecteurs externes]**. Sur la carte **[!UICONTROL Databricks Genie One]**, sélectionnez **[!UICONTROL Configurer]**.

1. Dans la boîte de dialogue **[!UICONTROL Configurer Databricks Genie One]**, renseignez les **[!UICONTROL paramètres de connexion]** :

   | Paramètre | Description |
   | --- | --- |
   | **[!UICONTROL nom d’hôte Workspace]** | Obligatoire. Nom d’hôte de votre espace de travail, tel que `<workspace>.cloud.databricks.com`, `<workspace>.gcp.databricks.com` ou `<workspace>.azuredatabricks.net`. |
   | **[!UICONTROL Workspace ID]** | Facultatif pour les URL par espace de travail. Requis lors de la connexion via une URL régionale [!DNL Databricks] personnalisée ou héritée. |

   Coworker remplit automatiquement l’URL **[!UICONTROL Serveur]** à partir des paramètres de l’espace de travail. Ne saisissez pas d’URL de MCP d’espace [!DNL Genie] héritée.

1. Sous **[!UICONTROL Authentification]**, saisissez les informations d’identification de votre application OAuth Workspace. Chaque membre autorise l’application avec sa propre identité [!DNL Databricks].

   | Paramètre | Description |
   | --- | --- |
   | **[!UICONTROL Identifiant du client]** | Obligatoire. Identifiant client affiché par [!DNL Databricks] après la création de la connexion à l’application. Un collègue l’utilise pour envoyer chaque personne à la page de connexion [!DNL Databricks]. |
   | **[!UICONTROL Secret client]** | Facultatif. Saisissez le secret uniquement si vous avez créé la connexion d’application en tant que client confidentiel. Sans secret client, l’application utilise une configuration client publique. |

   Le connecteur demande la portée `ai-gateway` pour l’accès [!DNL Genie One] et `offline_access` pour les jetons d’actualisation. Un jeton avec la portée `genie` renvoie un HTTP 403 de [!DNL Genie One]. N’utilisez pas `genie` à la place de `ai-gateway`.

   Pour obtenir des instructions d’enregistrement, sélectionnez **[!UICONTROL Configuration de l’application OAuth Workspace]**. Suivez le processus d’approbation de votre organisation pour l’application OAuth et l’accès qu’elle demande.

   ![Configurez la boîte de dialogue Databricks Genie One avec une URL de serveur générée automatiquement, des champs de nom d&#39;hôte d&#39;espace de travail et d&#39;ID d&#39;espace de travail, des informations d&#39;identification du client OAuth par personne, le protocole MCP et un délai de lecture de 300 secondes.](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. Vérifiez **[!UICONTROL les détails de la connexion]**, puis sélectionnez **[!UICONTROL Enregistrer la connexion]**. Le protocole est MCP et le délai d’attente de lecture est de 300 secondes.

1. Ouvrez la configuration de connexion enregistrée pour vous connecter et tester ses outils.

Le connecteur fournit les outils suivants :

| Outil | Description |
| --- | --- |
| `genie_ask` | Posez une question à [!DNL Genie]. |
| `genie_poll_response` | Vérifiez le statut d’une réponse qui est toujours en cours. |
| `genie_get_query_result` | Récupérez les résultats de la requête. |
| `genie_cancel_response` | Annuler une réponse. |

Un test réussi ne confirme pas que chaque membre dispose des autorisations [!DNL Databricks] requises.

## Utiliser le connecteur en tant que membre {#use-as-member}

Une fois qu’un administrateur a configuré le connecteur, ouvrez-le à partir de votre propre vue **[!UICONTROL Personnalisations]**. Les membres peuvent afficher et tester la connexion, mais ne peuvent pas la modifier ni la supprimer.

1. Ouvrez **[!UICONTROL Personnalisations]**, sélectionnez **[!UICONTROL Utilisateur]**, puis **[!UICONTROL Connecteurs externes]**.

1. Recherchez la carte **[!UICONTROL Databricks Genie One]**. Si votre organisation n’a pas configuré le connecteur, la carte indique **[!UICONTROL Non configuré]** et **[!UICONTROL Pas encore disponible. Votre administrateur doit configurer ceci.]** Il n’existe aucun bouton **[!UICONTROL Configurer]** pour les membres. Demandez donc à votre administrateur de [configurer le connecteur](#configure-organization).

1. Lorsque la carte indique **[!UICONTROL Connexion requise]**, ouvrez le connecteur, démarrez la connexion et connectez-vous à [!DNL Databricks] avec le compte prévu. Effectuez toutes les étapes d’authentification unique (SSO) ou d’authentification multifacteur (MFA) requises.

1. Après être revenu à Coworker, vérifiez que le connecteur affiche **[!UICONTROL Connecté]**. Vérifiez les outils activés par votre administrateur et sélectionnez **[!UICONTROL Tester la connexion]** si nécessaire.

   Un test réussi affiche **[!UICONTROL Connexion réussie]** et le nombre d’outils disponibles.

La vue Membre est en lecture seule. Elle affiche le statut de la connexion et les outils activés par votre administrateur. Vous ne saisissez pas le secret client OAuth de l’organisation et ne modifiez pas la sélection d’outils. Si la connexion échoue, les détails du connecteur affichent une erreur et des détails techniques. Copiez les détails techniques et partagez-les avec votre administrateur.

Un statut connecté ne garantit pas l’accès à des données spécifiques. Les autorisations de l’espace de travail [!DNL Databricks], [!DNL Genie] et des données s’appliquent toujours.

## Résolution des problèmes d’accès {#troubleshoot-access}

Si la configuration, la connexion ou l’accès échoue, vérifiez les points suivants auprès de votre administrateur :

| Problème | Éléments à vérifier |
| --- | --- |
| L’URL du serveur n’est pas résolue | Saisissez le nom d’hôte d’espace de travail correct. Incluez l’identifiant de l’espace de travail lors de l’utilisation d’une URL régionale personnalisée ou héritée. Un collègue génère l’URL du serveur à partir de ces paramètres. |
| La connexion OAuth échoue ou l’URL de redirection ne correspond pas | La connexion à l’application OAuth [!DNL Databricks] contient l’URL de redirection enregistrée pour l’environnement Coworker prévu. L’identifiant client et, s’ils sont utilisés, le secret client sont corrects. |
| [!DNL Genie One] renvoie HTTP 403 | Le jeton OAuth a la portée `ai-gateway`, et non la portée `genie`. Le connecteur demande également `offline_access` jetons d’actualisation. |
| La connexion a réussi, mais les requêtes [!DNL Genie] ont échoué | Le membre connecté dispose des autorisations d&#39;espace de travail, [!DNL Genie] et de données requises. Votre administrateur peut consulter les détails techniques et les outils activés. |
| Un membre ne peut pas voir ni configurer le connecteur | Un administrateur doit d’abord configurer [!DNL Databricks Genie One] dans la vue **[!UICONTROL Org]**. Les membres ne peuvent pas créer cette connexion. |
