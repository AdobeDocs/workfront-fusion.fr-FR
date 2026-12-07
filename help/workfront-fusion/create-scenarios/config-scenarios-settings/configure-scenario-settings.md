---
content-type: reference
title: Configurer les paramètres de scénario
description: Vous pouvez configurer des paramètres spécifiques pour les scénarios dans le panneau Paramètres du scénario .
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2005'
ht-degree: 29%
---
# Configurer les paramètres de scénario

Vous pouvez configurer des paramètres spécifiques pour les scénarios dans le panneau Paramètres du scénario .

>[!NOTE]
>
>Workfront Fusion effectue la transition de l’éditeur de scénarios vers une nouvelle expérience . Au cours de cette transition, les expériences classique et nouvelle sont disponibles et vous pouvez basculer entre elles à tout moment. Nous vous recommandons d’utiliser la nouvelle expérience . Pour plus d’informations, voir [Expériences nouvelles et classiques](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences) dans l’éditeur de scénarios d’article.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td> <p>Tout package de workflow Adobe Workfront et tout package d’automatisation et d’intégration Adobe Workfront</p><p>Workfront Ultimate</p><p>Packages Workfront Prime et Select, avec l’achat supplémentaire de Workfront Fusion.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licences Adobe Workfront</td> 
   <td> <p>Standard</p><p>Travail ou supérieur</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Produit</td> 
   <td>
   <p>Si votre organisation dispose d’un package Workfront Select ou Prime qui n’inclut pas l’automatisation et l’intégration de Workfront, elle doit acquérir Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Pour plus d’informations sur le contenu de ce tableau, consultez [Conditions d’accès requises dans la documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Ouvrir les paramètres du scénario

* [Ouvrir les paramètres du scénario dans la nouvelle expérience (recommandé)](#open-the-scenario-settings-in-the-new-experience-recommended)
* [Ouvrez les paramètres du scénario dans l’expérience classique.](#open-the-scenario-settings-in-the-classic-experience)

### Ouvrir les paramètres du scénario dans la nouvelle expérience (recommandé)

1. Cliquez sur **Scénarios** dans le panneau de gauche.
1. Recherchez le scénario souhaité, puis cliquez sur son nom.
1. Cliquez n’importe où sur le scénario pour accéder à l’éditeur de scénarios.
1. Cliquez sur l’icône **Paramètres du scénario** ![Icône Paramètres du scénario](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png) dans la zone Contrôles.

   Vous devrez peut-être d&#39;abord cliquer sur l&#39;icône des trois points dans la zone Contrôles pour l&#39;afficher.

   Dans le panneau [!UICONTROL Paramètres du scénario] qui s’affiche, vous pouvez configurer différents paramètres avancés pour le scénario.
1. Activez ou désactivez les paramètres du scénario, au besoin. Voir les [options des paramètres de scénario](#scenario-settings-options) ci-dessous.

### Ouvrez les paramètres du scénario dans l’expérience classique.

1. Cliquez sur **Scénarios** dans le panneau de gauche.
1. Recherchez le scénario souhaité, puis cliquez sur son nom.
1. Cliquez n’importe où sur le scénario pour accéder à l’éditeur de scénarios.
1. Cliquez sur l’icône en forme d’engrenage près du coin inférieur gauche de la page.

   ![Paramètres du scénario](assets/scenario-settings-350x221.png)

   Dans le panneau [!UICONTROL Paramètres du scénario] qui s’affiche, vous pouvez configurer différents paramètres avancés pour le scénario.
1. Activez ou désactivez les paramètres du scénario, au besoin. Voir les [options des paramètres de scénario](#scenario-settings-options) ci-dessous.

## Options des paramètres de scénario

### Description

Vous pouvez saisir ici une description du scénario, qui s’affichera dans la liste des scénarios. Les descriptions sont limitées à 240 caractères.

Cliquez sur **[!UICONTROL Décrire avec l’IA]** pour que l’IA génère automatiquement une description du scénario en fonction des modules et de la configuration du scénario.

### [!UICONTROL Traitement séquentiel]

Cette option force toutes les exécutions à se produire dans l’ordre. Elle est principalement pertinente pour les Webhooks et les exécutions incomplètes.

Lorsque le traitement séquentiel est activé, les exécutions parallèles du scénario sont désactivées.

**Webhooks instantanés** : si un déclencheur webhook est configuré comme `instant` et que le « traitement séquentiel » est activé, toutes les payloads webhook instantanés sont placées en file d’attente et traitées dans l’ordre dans lequel elles arrivent. Cela peut s’avérer utile lors du traitement d’événements provenant de systèmes externes dans un ordre exact.

>[!NOTE]
>
>Le traitement est automatiquement retardé car chaque payload est traitée avant le lancement de la suivante.

Le traitement séquentiel limite un scénario à un travailleur à la fois, ce qui peut le ralentir. Pour plus d’informations, voir [Traitement séquentiel](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing) dans l’article Accélérer les scénarios.

**Exécutions incomplètes** : si l’option « Exécutions incomplètes » est également activée, si une erreur se produit lors de l’exécution d’un scénario, celui-ci est mis en pause. L’un des événements suivants se produit ensuite :

* Si l’option Traitement séquentiel est **activée**, Workfront Fusion arrête le traitement de la séquence préexistante jusqu’à ce que toutes les exécutions incomplètes soient résolues.
* Si l’option Traitement séquentiel est **désactivée**, le scénario continue de s’exécuter selon son planning, accompagné de tentatives répétées de réexécuter les exécutions incomplètes.

  Pour plus d&#39;informations sur les exécutions incomplètes, consultez [Afficher et résoudre les exécutions incomplètes](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

  >[!NOTE]
  >
  >Le traitement séquentiel peut entraîner un retard dans l’exécution d’un scénario. Lorsqu’un scénario instantané se déclenche ou qu’un scénario prévu doit s’exécuter, si des exécutions incomplètes sont toujours dans la file d’attente, ce scénario ne commencera qu’après la fin de toutes les exécutions en attente.
  >
  >Si le cas d’utilisation de vos scénarios ne nécessite pas de traitement séquentiel, nous vous recommandons de désactiver l’option de traitement séquentiel.

  Pour plus d&#39;informations sur la planification, voir [Planifier un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Les données sont confidentielles.

Une fois qu’un scénario a été exécuté, vous pouvez afficher par défaut des informations sur les données qui ont été traitées par les modules du scénario. Si vous ne souhaitez pas que ces informations soient stockées, activez l’option [!UICONTROL Les données sont confidentielles].

>[!IMPORTANT]
>
>Si vous activez cette option, il peut être difficile de résoudre les erreurs qui peuvent se produire lors de l’exécution d’un scénario.

### [!UICONTROL Autoriser le stockage des exécutions incomplètes]

Cette option détermine la manière dont Adobe Workfront Fusion procède si une erreur se produit lors de l’exécution d’un scénario. Lorsque cette option est activée, le scénario est mis en pause et déplacé vers le dossier d’exécution incomplète. Cela vous permet de résoudre le problème et de reprendre l’exécution à l’endroit où le scénario s’est arrêté. Si cette option est désactivée, l’exécution du scénario s’arrête et une phase de restauration est lancée.

Pour plus d&#39;informations sur les exécutions incomplètes, consultez [Afficher et résoudre les exécutions incomplètes](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

### Activer la perte de données

Cette option concerne l’activation de la perte de données si Workfront Fusion ne parvient pas à enregistrer un lot dans la file d’attente des exécutions incomplètes (par exemple, en raison d’un manque d’espace libre). Lorsque cette option est activée, les données sont perdues afin d’éviter des interruptions dans l’exécution globale du scénario. Cela s’avère utile dans les cas où la priorité la plus élevée est l’exécution continue et où les données erronées entrantes ne sont pas si importantes.

Par ailleurs, lors de l’exécution d’un scénario, il peut arriver qu’un module rencontre un fichier plus volumineux que la taille maximale autorisée. Dans ce cas, Workfront Fusion se poursuit conformément au paramètre de l’option [!UICONTROL Activer la perte de données] et un message d’avertissement s’affiche.

Pour plus d&#39;informations sur les exécutions incomplètes, consultez [Afficher et résoudre les exécutions incomplètes](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

Pour plus d’informations sur la taille de fichier maximale, voir [Mécanismes de sécurisation des performances de Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files).

Pour plus d&#39;informations sur les avertissements, voir [Types d&#39;erreurs](/help/workfront-fusion/references/errors/error-processing.md).

### [!UICONTROL Validation automatique]

Le paramètre [!UICONTROL Validation automatique] s’applique aux transactions et définit le mode de traitement d’un scénario. Ce paramètre est activé par défaut pour les nouveaux scénarios.

* **Activé :** La phase de validation de chaque module commence immédiatement après la fin de la phase d&#39;opération de ce module. Les données sont validées immédiatement et ne peuvent pas être restaurées en cas d’erreur.
* **Désactivé :** aucune validation n’a lieu tant que la phase d’opération n’est pas terminée pour tous les modules du scénario.

Tous les modules ne prennent pas en charge la transactionnalité. Les transactions ne sont prises en charge que par les modules marqués de la balise « ACID ».

Désactivez la [!UICONTROL validation automatique] lorsque vous avez besoin que tous les modules réussissent avant que les modifications ne soient validées. Par exemple, désactivez-la lorsqu’une défaillance dans un module ultérieur doit annuler les modifications apportées par les modules précédents.

Pour plus d’informations sur la manière dont les paramètres de validation affectent les exécutions ayant échoué, voir [[!UICONTROL Dernier déclenchement de validation]](#commit-trigger-last) et [[!UICONTROL Autoriser le stockage des exécutions incomplètes]](#allow-storing-of-incomplete-executions).

### [!UICONTROL Dernier déclencheur de validation]

Le paramètre [!UICONTROL Valider le dernier] déclencheur contrôle à quel moment le module déclencheur est validé. Ce paramètre est activé par défaut pour les nouveaux scénarios.

* **Activé :** le déclencheur n’est validé qu’une fois le reste de l’exécution du scénario réussi. Si un module échoue, le déclencheur n’est pas validé, l’élément en échec est donc récupéré à nouveau lors de l’exécution suivante.
* **Désactivé :** le déclencheur est validé plus tôt dans l’exécution. Un élément qui échoue plus tard au cours de l’exécution peut être ignoré sans préavis.

Laissez le déclencheur [!UICONTROL Valider en dernier] activé, sauf si vous avez une raison spécifique de le désactiver. Par exemple, désactivez-la lorsque le retraitement d’un élément en échec provoquerait des effets secondaires en double.

### Nombre maximal de cycles

>[!NOTE]
>
>Vous devez activer la case à cocher **Afficher les paramètres avancés** pour voir cette option.


La définition de davantage de cycles peut s’avérer utile lorsque vous souhaitez empêcher l’interruption de connexion à un service tiers et vous assurer que tous les enregistrements sont traités dans un seul scénario d’exécution.

* Si le scénario commence par un déclencheur d’attente active, le paramètre définit le nombre maximal de cycles autorisés lors de l’exécution du scénario.

  Pour plus d’informations sur les déclencheurs d’interrogation, consultez [Déclencheurs d’interrogation](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers) dans la présentation du module d’article.

* Si le scénario commence par un déclencheur instantané, le paramètre est ignoré et tous les événements en attente sont traités lors d’une seule exécution de scénario, un événement par cycle.

  Pour plus d’informations sur les déclencheurs instantanés, consultez [Déclencheurs instantanés](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers) dans la présentation du module d’article.

* Si le scénario ne commence pas par un déclencheur (instantané/d’attente active), le nombre maximal de cycles spécifié est toujours effectué.

>[!BEGINSHADEBOX]

**Exemples :** Workfront > [!UICONTROL L’enregistrement Watch] recherche de nouveaux problèmes et Workfront >[!UICONTROL Convertir l’objet] convertit la nouvelle demande en projet et lui affecte le modèle approprié.

![Paramètres du scénario](assets/new-scenario-settings-ex-1.png)

Un paramètre [!UICONTROL cycles supplémentaires] est appliqué uniquement lorsque vous planifiez l’exécution de votre scénario. Lorsque vous utilisez le bouton [!UICONTROL Exécuter une seule fois], les paramètres du cycle sont pris en compte.

#### Le nombre maximal de cycles est défini sur 1 (valeur par défaut).

![Nombre maximal de cycles](assets/new-max-number-cycles.png)

Le Nombre maximal de cycles dans le module Workfront > Enregistrements de contrôle est défini sur `10`.
Si 100 requêtes sont envoyées à Workfront et que le champ Nombre maximal de cycles est défini sur 10, 90 fichiers ne sont pas traités après l’exécution d’un scénario. Les 10 fichiers suivants sont traités lors de la prochaine exécution planifiée du scénario.

#### Le nombre maximal de cycles est défini sur 10.

Le Nombre maximal de cycles dans le module Workfront > Enregistrements de contrôle est défini sur `10`.

Si 100 fichiers sont ajoutés au dossier Dropbox et que l’option Nombre maximal de cycles est définie sur 10, alors 10 fichiers sont traités au cours du premier cycle, les 10 fichiers suivants au cours du deuxième cycle, les 10 fichiers suivants au cours du troisième cycle, etc., jusqu’à ce que tous les fichiers soient traités.

Tous les fichiers sont traités dans un scénario d’exécution.

Les cycles déjà exécutés s’affichent dans la zone Historique de la page Détails du scénario.

Pour plus d&#39;informations sur cette page, voir [Détails du scénario](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md).

>[!ENDSHADEBOX]

Pour plus d’informations sur l’utilisation du Nombre maximal de cycles avec traitement séquentiel afin de contrôler la vitesse d’exécution d’un scénario, consultez [Traitement séquentiel par lots](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching) dans l’article Accélérer les scénarios.

### Nombre d’erreurs consécutives

Définit le nombre maximum de tentatives d&#39;exécution consécutives avant que l&#39;exécution d&#39;un scénario ne soit désactivée (à l&#39;exclusion de `DataError`, `DuplicateDataError`, `ModuleTimeoutError` et `ConnectionError`).

Pour plus d&#39;informations sur les erreurs, voir [Types d&#39;erreurs](/help/workfront-fusion/references/errors/error-processing.md).

>[!NOTE]
>
>Si un scénario commence par un déclencheur instantané, le paramètre est ignoré et le scénario est désactivé immédiatement une fois la première erreur survenue.

### Envoyer une notification en cas d’avertissement / Envoyer une notification en cas d’erreur / Envoyer une notification lorsque le scénario est désactivé

Pour définir un remplacement au niveau du scénario pour un type de notification, cochez ou décochez la case en regard du type de notification.

Pour plus d’informations sur les paramètres de notification, y compris les remplacements au niveau du scénario, voir [Définir des options de notification](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md).

### Journaux de débogage temporaires

>[!NOTE]
>
>* Les journaux de débogage temporaires ne sont disponibles que dans le nouveau concepteur de scénario et uniquement si la fonctionnalité est activée pour votre organisation.
>* La modification du paramètre nécessite l’autorisation de modifier le scénario.

Les détails des requêtes et des réponses ne sont pas conservés pour chaque exécution planifiée ou déclenchée, car ils nécessitent un stockage important. Exécuter une fois les conserve toujours.

Pour collecter les détails de requête et de réponse pour les exécutions régulières du scénario, choisissez la durée pendant laquelle les collecter :

* Pour la prochaine heure
* Pour le jour suivant
* Pour la prochaine exécution
* Pour les 10 exécutions suivantes

La modification s’applique immédiatement. Il n’est pas nécessaire d’enregistrer le scénario.

Lorsque les journaux de débogage temporaires sont actifs, le paramètre indique le moment où ils restent actifs jusqu’au, ou le nombre d’exécutions restantes. Pour arrêter la collecte des détails de la requête et de la réponse avant cette date, cliquez sur **Désactiver**.

Les journaux de débogage s’éteignent automatiquement lorsque le temps ou le nombre d’exécutions est écoulé. Chaque exécution compte, y compris les exécutions planifiées qui ne trouvent aucune nouvelle donnée.

>[!NOTE]
>
>Les journaux de débogage temporaires ne sont disponibles que dans la nouvelle expérience et uniquement si la fonctionnalité est activée pour votre organisation. Pour modifier ce paramètre, vous devez disposer des autorisations nécessaires pour modifier le scénario.

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### Pool de salariés

>[!NOTE]
>
>Ce paramètre n’est visible que si les deux conditions suivantes sont remplies :
>
>* Vous êtes un administrateur ou un propriétaire d’organisation
>* Plusieurs pools de collaborateurs sont associés à votre organisation

Ce paramètre affecte le scénario à un pool de collaborateurs spécifique associé à votre organisation, ce qui vous permet de dédier des ressources aux scénarios à priorité élevée.

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
