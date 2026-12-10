---
title: Gérer les crédits dans un collègue
description: Découvrez comment afficher l’utilisation du crédit, définir des limites de crédit mensuelles pour les utilisateurs et utilisatrices et comprendre les alertes dans Adobe CX Enterprise Coworker. Surveillez la consommation et contrôlez les dépenses de votre entreprise.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# Gérer les crédits dans Coworker {#manage-credits}

Utilisez la gestion du crédit dans Adobe CX Enterprise Coworker pour voir combien de crédits votre organisation et chaque utilisateur dépensent, et pour définir des limites de crédit mensuelles pour les utilisateurs. Les limites de crédit vous aident à maintenir l’utilisation des collègues dans votre licence.

>[!NOTE]
>
>La gestion du crédit se déploie progressivement. Si vous ne voyez pas les **[!UICONTROL crédits]** dans les **[!UICONTROL paramètres d’administration]**, votre organisation ne les a pas encore.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## Avant de commencer {#before-you-begin}

Vous devez être un administrateur de collègues pour afficher l&#39;utilisation du crédit ou définir des limites de crédit. Vous n’avez pas besoin de licence Adobe Experience Platform pour utiliser la gestion du crédit.

* Votre entreprise doit disposer d’une licence de collaborateur qui inclut des crédits.
* Vous devez être **[!UICONTROL administrateur système]** pour votre organisation ou **[!UICONTROL administrateur de produit]** sur [!DNL Adobe Experience Platform] dans [!DNL Adobe Admin Console]. Pour plus d&#39;informations, consultez [Contrôle d&#39;accès pour Coworker](./access-control.md#add-coworker-admins).

Les utilisateurs qui ne sont pas administrateurs ne voient pas les **[!UICONTROL paramètres d&#39;administration]**.

## Fonctionnement de la gestion du crédit {#how-credits-work}

Chaque organisation dispose d&#39;un nombre total de crédits de licence pour la période de son contrat. Un collègue utilise les crédits comme tout le monde les utilise. La gestion du crédit offre aux administrateurs les contrôles suivants :

* **Visibilité :** Affichez les crédits sous licence, consommés et disponibles pour votre organisation, l’utilisation au fil du temps et l’utilisation pour chaque utilisateur.
* **Limites :** définissez une limite de crédit mensuelle pour chaque utilisateur.
* **Alertes :** Les utilisateurs et les administrateurs reçoivent des notifications lorsque l’utilisation approche d’une limite.
* **Application :** lorsqu’un utilisateur atteint une limite, Coworker bloque les nouvelles invites de cet utilisateur jusqu’à ce que la limite soit réinitialisée ou que vous l’augmentiez.

Les limites sont désactivées par défaut. Tant que vous n’avez pas défini de limite, rien ne change pour vos utilisateurs. Les limites de crédit s’appliquent aux utilisateurs individuels. Les limites des groupes d’utilisateurs ne sont pas encore disponibles.

## Ouvrir la gestion du crédit {#open-credit-management}

1. Ouvrez l’expérience Collègue . Pour obtenir des instructions, voir [Connexion à un collègue](/help/chat/ui-guide.md#sign-in).
1. Ouvrez le menu du profil et cliquez sur **[!UICONTROL Paramètres d’administration]**.
1. Cliquez sur **[!UICONTROL Crédits]**.

   La page **[!UICONTROL Crédits]** s’ouvre avec deux onglets : **[!UICONTROL Aperçu]** et **[!UICONTROL Utilisation du crédit]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## Afficher l’utilisation du crédit {#view-credit-usage}

Utilisez la vue d’utilisation pour surveiller la consommation pour votre organisation et pour chaque utilisateur. Les données d’utilisation sont actualisées dans les quatre heures, de sorte que l’activité récente peut ne pas encore apparaître.

1. [Ouvrir la gestion du crédit](#open-credit-management).

   ![Page de crédits affichant l&#39;utilisation du contrat, l&#39;utilisation pour la période sélectionnée et les graphiques d&#39;utilisation.](./assets/credits-overview.png)

1. Cliquez Sur **[!UICONTROL Aperçu]**.
1. Select un type de période du premier menu déroulant, par exemple **[!UICONTROL Mois]**.
1. Select un point à l’aide des flèches ou du deuxième menu déroulant.

   Toutes les dates sont au format UTC. La page affiche la date d’exécution des données.

1. Consultez **[!UICONTROL Utilisation du contrat]**, qui affiche votre utilisation pour toute la période du contrat.

   * Une barre de progression affiche les crédits utilisés sur le total de vos crédits contrat, par exemple, 3 297 des 40 000 crédits utilisés (8 %), et les crédits restants.
   * Un indicateur de statut indique si vous êtes dans la limite, par exemple **[!UICONTROL Dans la limite]**.
   * La source de données (**[!UICONTROL Utilisation de la licence]**) et la date et l’heure de la dernière mise à jour s’affichent sous la barre de progression.

1. Consultez les fiches récapitulatives pour la période sélectionnée.

   * **[!UICONTROL Crédits de contrat]** affiche les crédits inclus dans votre contrat, avec les dates de début et de fin de la période du contrat.
   * **[!UICONTROL Utilisé]** affiche les crédits utilisés au cours de la période sélectionnée, par rapport à la période précédente.
   * **[!UICONTROL Restant]** affiche les crédits qui restent dans votre contrat, avec l&#39;utilisation moyenne quotidienne pour la période sélectionnée.

   Les crédits consommés sont réinitialisés à l’anniversaire de la date de début de votre licence. Les crédits inutilisés ne sont pas reportés.

1. Consultez les graphiques d’utilisation.

   * **[!UICONTROL Utilisation cumulée]** affiche le total cumulé des crédits utilisés au cours de la période sélectionnée.
   * **[!UICONTROL Utilisation quotidienne]** affiche les crédits utilisés chaque jour de la période sélectionnée. Une ligne en pointillé indique la moyenne quotidienne.
   * **[!UICONTROL Totaux mensuels]** affiche les crédits utilisés pour chaque mois de la période contractuelle. Select un mois pour l&#39;afficher. Le premier mois ne peut couvrir qu&#39;une partie du mois si la période de votre contrat commence à mi-parcours.

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. Cliquez sur **[!UICONTROL Utilisation du crédit]**.
1. Consultez le tableau des utilisateurs.

   La page affiche la date de réinitialisation de l’utilisation, ainsi que la date et l’heure de la dernière mise à jour des limites. Le tableau comporte les colonnes suivantes.

   * **[!UICONTROL Utilisateur]** affiche le nom et l&#39;adresse e-mail de chaque utilisateur. Cliquez sur l’en-tête de colonne pour trier le tableau.
   * **[!UICONTROL Crédits ce mois-ci]** affiche les crédits que l&#39;utilisateur a utilisés ce mois-ci.
   * **[!UICONTROL Limite mensuelle]** affiche la limite de l&#39;utilisateur ou **[!UICONTROL Aucune limite]** si l&#39;utilisateur est exempté.
   * **[!UICONTROL % de la limite]** affiche le pourcentage de la limite que l’utilisateur a utilisé, avec une barre de progression.
   * **[!UICONTROL Statut]** indique si l&#39;utilisateur est **[!UICONTROL actif]**, **[!UICONTROL inactif]** ou a atteint la limite (**[!UICONTROL Limite atteinte]**).

   Un compteur au-dessus du tableau indique le nombre d’utilisateurs répertoriés, par exemple 50 sur 126. Pour trouver un utilisateur, saisissez un nom ou une adresse e-mail dans **[!UICONTROL Rechercher]**.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

Pour accéder aux paramètres des limites, cliquez sur **[!UICONTROL Gérer les limites]** dans l’onglet **[!UICONTROL Aperçu]**.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>Les crédits affichés dans Coworker comptent uniquement les crédits Coworker. Le total des crédits AI dans l’utilisation de licence [!DNL Adobe Experience Platform] inclut également les crédits d’autres agents, tels que ceux de [!DNL Adobe Experience Manager]. Les deux chiffres diffèrent pour cette raison.

## Définir des limites de crédit mensuelles {#set-credit-limits}

Définissez une limite de crédit mensuelle pour contrôler le nombre de crédits que chaque utilisateur peut dépenser. Vous pouvez définir des limites pour un utilisateur, une sélection d’utilisateurs ou tous les utilisateurs. Les limites sont réinitialisées au début de chaque mois civil (UTC), quelle que soit la période de votre contrat. L’onglet **[!UICONTROL Utilisation du crédit]** affiche la date de la prochaine réinitialisation.

1. [Ouvrir la gestion du crédit](#open-credit-management).
1. Cliquez sur **[!UICONTROL Utilisation du crédit]**.

   ![Onglet Utilisation du crédit affichant le tableau des utilisateurs avec leurs limites mensuelles et le bouton Définir la limite pour tous les utilisateurs.](./assets/credit-usage.png)

   Le tableau répertorie les utilisateurs et les comptes techniques (de service) ayant accès à Coworker. Les utilisateurs bloqués par Coworker ne sont pas éligibles et ne reçoivent pas de crédits.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select les utilisateurs pour lesquels définir une limite.

   * Pour sélectionner un utilisateur, cliquez sur l’icône de modification dans la ligne correspondante.
   * Pour sélectionner plusieurs utilisateurs, cochez la case en regard de chaque utilisateur, puis cliquez sur **[!UICONTROL Définir la limite]**. Pour rechercher des utilisateurs, saisissez un nom ou une adresse e-mail dans **[!UICONTROL Rechercher]**.
   * Pour sélectionner tous les utilisateurs, cliquez sur **[!UICONTROL Définir une limite pour tous les utilisateurs]**.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. Sélectionnez l’une des options suivantes.

   * **[!UICONTROL Limite suggérée] :** Un collègue calcule une limite mensuelle pour chaque utilisateur. Pour plus d&#39;informations, consultez [Comment la limite suggérée est calculée](#suggested-limit).
   * **[!UICONTROL Limite personnalisée] :** Entrez le nombre de crédits que les utilisateurs sélectionnés peuvent dépenser chaque mois. Par exemple, saisissez 100 pour limiter 50 utilisateurs sélectionnés à 100 crédits par mois chacun. Saisissez 0 pour permettre à l&#39;utilisateur d&#39;ouvrir Coworker mais en l&#39;empêchant d&#39;envoyer des invites.
   * **[!UICONTROL Aucune limite] :** exempter les utilisateurs sélectionnés de la limite. Leur utilisation fait toujours l’objet d’un suivi. Utilisez cette option pour les utilisateurs qui ont besoin d’explorer ce que peut faire un collègue, comme les cadres ou les administrateurs.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Examinez le résumé de votre sélection.
1. Cliquez sur **[!UICONTROL Appliquer]**.

   La liste des utilisateurs affiche désormais la limite mensuelle pour chaque utilisateur sélectionné. Les nouveaux utilisateurs reçoivent la limite par défaut à partir de leur première utilisation, si vous en définissez une.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### Méthode de calcul de la limite suggérée {#suggested-limit}

La limite suggérée divise les crédits disponibles chaque mois par le nombre d’utilisateurs éligibles et arrondit le résultat à la centaine de crédits la plus proche. Les crédits disponibles chaque mois correspondent aux crédits restants pour la période contractuelle en cours divisés par les mois restants du contrat. Les utilisateurs éligibles sont les utilisateurs qui ont accès à Coworker et ne sont pas exemptés. Un collègue recalcule la suggestion lors du renouvellement de votre contrat.

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## Comprendre les alertes et les limites {#alerts-and-enforcement}

Un collègue avertit les utilisateurs et les administrateurs lorsque l’utilisation approche d’une limite mensuelle et il applique la limite lorsqu’un utilisateur ou une utilisatrice l’atteint. Les alertes ne démarrent qu’après avoir défini une limite.

| Utilisation | Ce que voient les utilisateurs | Ce que les administrateurs reçoivent |
| --- | --- | --- |
| 80 % ou 90 % de la limite | Un avertissement au-dessus de la barre d’invite et une notification, une fois par seuil chaque mois. | Lorsque le premier utilisateur de votre organisation atteint 80 %, les administrateurs et administratrices reçoivent une notification immédiate. Les utilisateurs ultérieurs s’affichent dans un résumé hebdomadaire. |
| 100 % de la limite | Les nouvelles invites sont bloquées. La barre d’invite est désactivée et un message indique qui contacter. | Le résumé hebdomadaire inclut les utilisateurs qui ont atteint leur limite. |

Gardez à l’esprit les éléments suivants :

* Une invite qui a déjà commencé se termine toujours, même si elle fait passer la limite à l’utilisateur. Un collègue vérifie la limite avant le début de chaque invite.
* Un bloc peut prendre effet jusqu’à 20 minutes après qu’un utilisateur ou une utilisatrice dépasse sa limite.
* Le résumé hebdomadaire est envoyé le lundi à 09:00 UTC. Il indique le nombre d’utilisateurs à 80 % ou plus de leur limite et le nombre à 100 %, sans nom individuel. Vous ne pouvez pas changer le jour ou l&#39;heure.
* Les notifications sont envoyées aux canaux que chaque personne a sélectionnés dans ses préférences. Les utilisateurs et les administrateurs ne reçoivent pas d’e-mail dédié.
* Les alertes au niveau de l’organisation, par exemple lorsque l’ensemble de l’organisation atteint 80 % de ses crédits sous licence, ne sont pas encore disponibles.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

Lorsqu’un utilisateur est bloqué, il peut ouvrir une boîte de dialogue qui répertorie les administrateurs de votre organisation avec leurs noms et adresses e-mail. Pour permettre à l&#39;utilisateur de continuer, [augmentez ou supprimez sa limite mensuelle](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## Plus d’aide sur cette rubrique {#more-help}

* [Contrôle d’accès pour Coworker](./access-control.md)
* [Événements de collaborateur d’audit](./audit.md)
