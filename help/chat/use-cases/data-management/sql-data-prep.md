---
title: Préparation et gestion des données avec SQL
description: Découvrez comment générer, prévisualiser, optimiser, résoudre les problèmes et planifier des requêtes SQL dans Coworker à l’aide de Data Distiller.
keywords: Collègue, SQL, Distiller de données, Query Service, préparation des données SQL, planification des requêtes
solution: Experience Platform,CX Enterprise
source-git-commit: dbf7fcb4bef28ceee19b5e30feef5ff50ecb0988
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 3%
---
# Préparation et gestion des données avec SQL

Préparez et gérez vos données Adobe Experience Platform avec SQL à l’aide d’invites en langage naturel dans Adobe CX Enterprise Coworker. Utilisez la préparation des données SQL pour générer, prévisualiser, optimiser, résoudre les problèmes et planifier des requêtes [Distiller de données](https://experienceleague.adobe.com/fr/docs/experience-platform/query/data-distiller/overview) dans une conversation.

>[!AVAILABILITY]
>
>La préparation des données SQL dans Coworker est disponible en disponibilité limitée.

## Conditions préalables {#prerequisites}

Avant d’utiliser la préparation des données SQL dans Coworker, vérifiez que vous disposez des éléments suivants :

- Un droit Data Distiller.
- Accès à Coworker.

## Prise en main {#get-started}

Pour commencer, ouvrez Collègue et saisissez une demande en langage naturel qui décrit la tâche SQL ou le résultat que vous souhaitez obtenir.

Vous pouvez identifier les jeux de données à utiliser dans votre requête. Si des informations supplémentaires sont nécessaires pour terminer la tâche, le collègue peut poser des questions de suivi avant de continuer.

Une fois que Coworker a généré ou mis à jour le code SQL, vous pouvez continuer la conversation pour prévisualiser les résultats, affiner la requête, l’enregistrer ou la planifier pour une exécution récurrente.

Pour obtenir des conseils sur l’utilisation de l’interface Coworker, consultez le [Guide de l’interface utilisateur Coworker](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/ui-guide).

## Fonctionnalités prises en charge {#supported-capabilities}

Vous pouvez utiliser la préparation des données SQL pour les tâches suivantes :

| Fonctionnalité | Description |
| --- | --- |
| **Création SQL** | Générez le code SQL à partir d’une description en langage naturel de l’opération de données que vous souhaitez effectuer. |
| **Optimisation SQL** | Analysez une requête de Distiller de données existante et optimisez-la pour optimiser les performances tout en préservant ses résultats prévus. |
| **Diagnostic et correction d&#39;erreurs SQL** | Diagnostiquer les erreurs dans une requête SQL existante, expliquer la cause première et générer le code SQL corrigé. |
| **Planification des requêtes et alertes** | Enregistrez et planifiez des requêtes pour une exécution récurrente et configurez les alertes de requêtes prises en charge. |

## Préparation et gestion des requêtes SQL {#work-with-sql-data-preparation}

Combinez les fonctionnalités de préparation des données SQL dans la même conversation de Coworker pour affiner une requête et la planifier pour une exécution récurrente.

Par exemple, vous pouvez effectuer les opérations suivantes :

1. Décrivez le résultat souhaité et générez du code SQL.
2. Prévisualisez les résultats de la requête.
3. Affiner la requête ou poser des questions sur le SQL généré.
4. Enregistrez la requête.
5. Planifiez la requête pour une exécution récurrente et configurez des alertes.

Un collègue peut poser des questions de suivi lorsque des informations supplémentaires sont nécessaires, par exemple pour identifier le jeu de données approprié ou confirmer le fuseau horaire d’un planning.

Un aperçu de requête renvoie jusqu’à cinq lignes. Pour exécuter et utiliser des requêtes directement dans Experience Platform, consultez le [guide de l’interface utilisateur de Query Editor](https://experienceleague.adobe.com/fr/docs/experience-platform/query/ui/user-guide).

<!-- To run a read-only query and retrieve more rows in Coworker, use [Execute Query](../data-insights/sql-execution.md). -->

![Réponse d&#39;un collègue affichant un aperçu de cinq lignes des résultats de la requête SQL et des options permettant d&#39;enregistrer la requête en tant que modèle ou de la planifier pour une exécution récurrente.](../../assets/sql-data-prep/query-preview.png)

### Générer le code SQL à partir du langage naturel {#generate-sql}

Décrivez le résultat ou la transformation de données que vous souhaitez obtenir et demandez à Coworker de générer le code SQL correspondant.

Pour générer du code SQL à partir des données correctes, Coworker peut identifier et valider les jeux de données impliqués. Si votre requête ne fournit pas suffisamment d’informations pour identifier le jeu de données approprié, le collègue peut poser des questions de suivi avant de continuer.

Par exemple :

> Bonjour ! À l’aide de test_luma_web_events_1000, résumez l’engagement client par type d’événement. Afficher le type d’événement, le nombre total d’événements et les clients uniques. Renvoie une ligne par type d’événement et trie les résultats par client(e)s unique(e)s du plus haut au plus bas.

Coworker renvoie le code SQL généré et peut exécuter la requête pour prévisualiser les résultats.

![Réponse du collaborateur affichant le code SQL généré pour résumer l&#39;engagement client par type d&#39;événement, suivie d&#39;un aperçu sous forme de tableau du nombre total d&#39;événements et de clients uniques et d&#39;une analyse des résultats.](../../assets/sql-data-prep/authoring-result.png)


### Optimiser le SQL existant {#optimize-sql}

Pour améliorer les performances d’une requête de Distiller de données existante sans modifier ses résultats attendus, demandez à vos collaborateurs d’optimiser le code SQL.

Vous pouvez demander à votre collègue d’expliquer les modifications, de comparer le code SQL d’origine et le code SQL optimisé, et de fournir des informations de validation ou de plan de requête.

Par exemple :

> Optimisez les performances de la requête suivante pour la Distiller de données tout en conservant exactement les mêmes résultats. Expliquez ce que vous avez modifié et pourquoi la requête optimisée est logiquement équivalente.
>
> ```sql
> SELECT
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status,
>         COUNT(o.order_id) AS total_orders,
>         SUM(CAST(o.order_total AS DOUBLE)) AS total_revenue
> FROM test_luma_profiles_1000 p
> INNER JOIN test_luma_orders_1000 o
>         ON p.customer_id = o.customer_id
> GROUP BY
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status
> ORDER BY total_revenue DESC;
> ```
>
> Envoyez-moi la réponse complète, en particulier le code SQL d’origine, le code SQL optimisé, l’explication de l’équivalence et les résultats EXPLAIN/validation.

Si la requête fournie est déjà optimisée, Coworker peut déterminer qu’aucune modification n’est nécessaire et expliquer son évaluation.

![Réponse d&#39;un collègue analysant une requête SQL existante à des fins d&#39;optimisation et expliquant qu&#39;aucune modification n&#39;est nécessaire, avec des résultats de plan de requête et une évaluation d&#39;équivalence.](../../assets/sql-data-prep/optimize-query.png)

Le code SQL généré par la fonctionnalité de création SQL est déjà optimisé. Vous n’avez pas besoin d’envoyer le code SQL nouvellement généré séparément pour l’optimisation.

Pour connaître la syntaxe SQL et les commandes prises en charge, consultez la [référence SQL de Query Service](https://experienceleague.adobe.com/fr/docs/experience-platform/query/sql/overview).

### Diagnostic et correction des erreurs SQL {#diagnose-sql-errors}

Si une requête existante échoue, demandez à vos collègues d’identifier la cause et de corriger le code SQL.

Mon collègue analyse la requête, identifie la cause de l’erreur, explique le problème et fournit le code SQL corrigé.

Par exemple :

> Bonjour ! La requête suivante échoue. Diagnostiquez l’erreur, expliquez sa cause première et fournissez une requête corrigée :
>
> ```sql
> SELECT
>         o.order_id,
>         o.product_id,
>         p.product_name,
>         o.order_total
> FROM test_luma_orders_1000 o
> JOIN test_luma_product_catalog_1000 p
>         ON o.productid = p.productid;
> ```
>
> La requête corrigée doit utiliser les champs d’ID de produit appropriés des deux jeux de données.

Une fois que Coworker a corrigé la requête, demandez-lui d’exécuter la requête et de prévisualiser les résultats.

![Réponse du collaborateur diagnostiquant une erreur de requête SQL due à des noms de champ d&#39;ID de produit incorrects et fournissant le code SQL corrigé qui utilise les champs product_id.](../../assets/sql-data-prep/diagnose-error.png)

### Planifier des requêtes et configurer des alertes {#schedule-queries}

Après avoir généré, corrigé ou prévisualisé une requête, poursuivez la conversation pour enregistrer et planifier l’exécution périodique de la requête.

Par exemple :

> Planifiez l’exécution de cette requête tous les jours à 6 h 00. Configurez une alerte en cas d’échec de la requête.

Si les informations requises sont manquantes ou ambiguës, le collaborateur pose des questions de suivi avant de créer le planning. Par exemple, il peut vous demander de confirmer le fuseau horaire associé à une heure d’exécution demandée.

Après avoir confirmé les détails de planification requis, Coworker renvoie un résumé du modèle de requête enregistré, du planning, du fuseau horaire, du statut et de l&#39;alerte d&#39;échec.

![Réponse d&#39;un collègue confirmant une requête SQL planifiée, y compris le modèle enregistré, le planning, le fuseau horaire, la date de fin, le statut du planning et l&#39;alerte d&#39;échec.](../../assets/sql-data-prep/schedule-query.png)

Pour obtenir des informations détaillées sur les plannings de requête, les paramètres de périodicité, les jeux de données de sortie et les alertes, consultez [Plannings de requête](https://experienceleague.adobe.com/fr/docs/experience-platform/query/ui/query-schedules).

## Étapes suivantes {#next-steps}

<!-- To use your SQL queries in other Coworker workflows, see the following guides: -->

<!-- - [Execute Query in Coworker](../data-insights/sql-execution.md) to run read-only SQL queries and inspect the results. -->
<!-- - [Create an audience with SQL in Coworker](../audiences/create-audience.md) to define, create, and refresh audiences using data lake datasets. -->

Pour plus d’informations sur les fonctionnalités de Data Distiller et de Query Service sous-jacentes, consultez les guides suivants :

- [Présentation de Data Distiller](https://experienceleague.adobe.com/fr/docs/experience-platform/query/data-distiller/overview)
- [Guide de l’interface utilisateur de Query Editor](https://experienceleague.adobe.com/fr/docs/experience-platform/query/ui/user-guide)
- [Plannings de requête](https://experienceleague.adobe.com/fr/docs/experience-platform/query/ui/query-schedules)
- [Référence SQL de Query Service](https://experienceleague.adobe.com/fr/docs/experience-platform/query/sql/overview)
