---
title: Mémoire de collègue
description: Découvrez les préférences prises en charge dans la mémoire de collègue et leur utilisation dans les conversations. Explorez les valeurs par défaut de travail, les styles de réponse et les limites de la portée de la mémoire.
role: User, Developer
level: Beginner, Intermediate
last-substantial-update: 2026-09-22
jira: KT-22451
source-git-commit: 9efe06fee621cfb7c86ba6c05a12ba40803671b7
workflow-type: tm+mt
source-wordcount: '677'
ht-degree: 0%
---

# Mémoire dans un collègue

Utilisez la mémoire dans Adobe CX Enterprise Coworker pour enregistrer les préférences professionnelles prises en charge et les valeurs par défaut de travail dans les conversations. Demandez explicitement à votre collègue de se souvenir d’une préférence afin de ne pas avoir à la répéter.

Un collègue applique automatiquement les préférences enregistrées lorsqu’elles sont pertinentes pour une conversation ultérieure. Il ne crée pas automatiquement des souvenirs à partir d&#39;habitudes déduites ou d&#39;une conversation ordinaire.

<!-- Publication review: Target release is December 16, 2026, for all Coworker customers. Coordinate publication with the release. Capacity limits remain unconfirmed. -->

## Préférences prises en charge {#understanding-memory}

Enregistrez les préférences dans ces quatre groupes. Chaque exemple demande explicitement une préférence pour une utilisation ultérieure.

| Groupe de préférences | Contenu pris en charge | Exemple de requête |
| --- | --- | --- |
| Rôle et identité | Rôle professionnel, intitulé de la fonction, équipe ou nom préféré. | Rappelez-vous que je suis un stratège en marketing. |
| Contexte de travail / Valeurs par défaut | Espace de travail par défaut, sandbox, jeu de données, vue de données, suite de rapports, environnement ou fuseau horaire, ainsi que les préférences de création de rapports. | Rappelez-vous que mon fuseau horaire par défaut est America/Denver. |
| Style de réponse/interaction | Ton, concision, détails explicatifs ou structure de réponse. | Donnez-moi toujours un bref aperçu avant d’obtenir une explication détaillée. |
| Formatage de la sortie et des artefacts | Format de diffusion préféré (tableau, graphique ou fichier, par exemple). | N’oubliez pas que je préfère les résultats dans un tableau. |

Le rôle et l’identité couvrent le contexte professionnel, et non les informations personnelles illimitées.

## Enregistrer une préférence {#storing-preferences-in-memory}

Indiquez la préférence que vous souhaitez que Coworker conserve, plutôt que de supposer qu’il apprendra d’un commentaire de passage.

1. Demandez à votre collègue de se souvenir d’une préférence prise en charge, telle que votre sandbox par défaut ou votre format de sortie préféré.
1. Consultez la carte de confirmation ou la notification dans le chat lorsque Coworker enregistre, met à jour ou supprime une mémoire.

Un collègue évalue si une préférence demandée est valide avant de l’enregistrer.

## Contenu de mémoire non pris en charge {#unsupported-memory-content}

Une requête explicite ne développe pas ce que la mémoire prend en charge. Le contenu suivant ne relève pas de la portée de la mémoire de cette version :

| Contenu | Exemple |
| --- | --- |
| Règles commerciales ou logique | Une définition commerciale de la résiliation correspond à 90 jours d’inactivité. |
| Glossaire ou mappages terminologiques | Mappage des commandes en ligne à une mesure d’analyse spécifique. |
| Workflows ou procédures réutilisables | Procédure permanente de préparation et de publication d’un rapport de campagne. |

Conservez les valeurs par défaut de travail distinctes de la signification commerciale. Une vue de données par défaut identifie l’endroit où vous travaillez généralement. Il ne définit pas de mesure, de calcul ni de mappage terminologique.

## Préférences enregistrées dans les conversations {#saved-preferences-in-conversations}

Un collègue applique les préférences enregistrées lorsqu’elles sont pertinentes. Toutes les préférences n’affectent pas toutes les réponses.

Par exemple, enregistrez votre vue de données par défaut et votre préférence pour les tableaux. Lors d’une conversation Analytics ultérieure, mes collègues peuvent utiliser ces préférences lors de la sélection du contexte de travail et de la présentation des résultats.

Cet exemple couvre la vue de données par défaut et le format de présentation, et non un calcul commercial ou une définition de mesure enregistrée.

Vous pouvez également demander des préférences de création de rapports pour les jeux de données, les suites de rapports, les dimensions et les filtres. Le collaborateur évalue si chaque préférence demandée est valide. Ces préférences n’étendent pas la portée de la mémoire aux règles métier ou aux mappages terminologiques.

## Gérer vos souvenirs {#managing-memory}

Gérez les mémoires au niveau de l’utilisateur. Accédez à **[!UICONTROL Personnalisations]** > **[!UICONTROL Mémoire]** pour afficher les mémoires enregistrées, les supprimer ou désactiver la mémoire.

Pour modifier une préférence enregistrée, demandez à un collègue de la mettre à jour dans la conversation. Par exemple, rappelez-vous que vous préférez désormais les tableaux aux graphiques.

Consultez la carte de confirmation ou la notification dans le chat lorsque Coworker met à jour ou supprime une mémoire.

<!-- Draft review: Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

## Mémoire et historique des conversations {#memory-vs-conversation-history}

Utilisez l’historique des conversations pour revenir à une conversation précédente et vérifier ce qui s’est passé. Utilisez la mémoire pour transférer les préférences sélectionnées dans les conversations ultérieures.

La mémoire n&#39;est pas un enregistrement de chaque conversation. L’enregistrement d’une préférence ne conserve pas un rapport, une analyse ou un workflow de campagne complet pour une exécution ultérieure.

## Mémoire et contexte commercial {#memory-vs-business-context}

Utilisez la mémoire pour vos préférences prises en charge et vos paramètres de travail par défaut. Le contexte commercial concerne une signification organisationnelle partagée plutôt que les préférences de réponse individuelles.

La mémoire ne remplace pas les sources de données organisationnelles, les autorisations ou les contrôles de gouvernance. Ne l’utilisez pas comme base de connaissances de l’organisation.

## Limites de la mémoire {#important-considerations}

Traitez la mémoire comme une personnalisation et non comme un système d’enregistrement. Ne vous y fiez pas en tant que source faisant autorité pour les données client, les performances de campagne, les exigences légales ou les décisions de sécurité.

Les mémoires enregistrées n’expirent pas par défaut.

Une valeur par défaut enregistrée n’accorde pas l’accès aux produits ou données Adobe, ne fournit pas d’autorisations supplémentaires ou ne remplace pas les contrôles de gouvernance. Suivez les politiques de votre entreprise et les conseils de l’administrateur.
