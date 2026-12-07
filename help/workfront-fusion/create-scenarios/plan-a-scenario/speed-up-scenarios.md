---
title: Accélérer les scénarios
description: Découvrez comment les pools de programmes de travail, les paramètres de scénario et la conception de scénario affectent la vitesse d'exécution des scénarios et comment les accélérer, les ralentir ou les contrôler.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# Accélérer les scénarios

Les scénarios partagent un pool de travail. Chaque paramètre ou modèle de cet article déplace un scénario sur une ligne, du plus rapide au plus contrôlé. La vitesse dépend du nombre de programmes de travail qu’un scénario peut utiliser en même temps et de la durée pendant laquelle chaque exécution en contient un.

![Cinq méthodes pour traiter 20 messages, des programmes de travail parallèles aux lots planifiés](assets/speed-options-overview.gif)

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Package Adobe Workfront</td>
   <td>
   <p>Tout package de workflow Adobe Workfront et tout package d’automatisation et d’intégration Adobe Workfront</p>
   <p>Workfront Ultimate</p>
   <p>Packages Workfront Prime et Select, avec l’achat supplémentaire de Workfront Fusion.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Licences Adobe Workfront</td>
   <td>
   <p>Standard</p>
   <p>Travail ou supérieur</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Produit</td>
   <td>
   <p>Si votre organisation dispose d’un package Workfront Select ou Prime qui n’inclut pas l’automatisation et l’intégration de Workfront, elle doit acquérir Adobe Workfront Fusion.</p>
   </td>
  </tr>
 </tbody>
</table>

Pour plus d’informations sur le contenu de ce tableau, consultez [Conditions d’accès requises dans la documentation Workfront](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Comment les scénarios partagent les programmes de travail

Les scénarios sont affectés à un pool de travail et leurs Webhooks placent les messages dans la file d’attente unique du pool. La piscine compte des dizaines de travailleurs, et chaque travailleur libre reçoit immédiatement le message suivant. Les messages s’exécutent en parallèle, ce qui est le moyen le plus rapide de drainer une file d’attente.

![Trois scénarios placent les messages dans une file d&#39;attente partagée tandis que les collaborateurs libres prennent chacun le message suivant](assets/speed-shared-queue-and-workers.gif)

Pour plus d&#39;informations sur les pools de programmes de travail, voir [Pools de programmes de travail](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md).

## Comment aller plus vite

Pour accélérer un scénario, procédez comme suit :

* **Utiliser des programmes de travail parallèles :** Il s’agit du flux normal, décrit dans [Comment les scénarios partagent les programmes de travail](#how-scenarios-share-workers). Chaque travailleur libre reçoit le message suivant.
* **Laisser le traitement séquentiel désactivé :** Un scénario peut alors utiliser autant de programmes de travail que possible. Pour plus d&#39;informations, voir [Traitement séquentiel](#sequential-processing).
* **Prenez des lots plus volumineux :** traitez davantage de messages par appel ou par exécution. Pour plus d&#39;informations, voir [Lot selon un calendrier](#batch-on-a-schedule).
* **Supprimer ou raccourcir les périodes de sommeil :** Chaque période de sommeil retient un travailleur qui ne fait rien. Pour plus d&#39;informations, voir [Mises en veille](#sleeps).

Pour plus d&#39;informations sur la modification des paramètres de scénario, consultez [Configurer les paramètres de scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md).

### Lot selon un planning

Lorsqu’une API accepte des fichiers en blocs de 5, un scénario planifié chaque minute importe 5 fichiers par exécution. Le débit correspond à la taille du lot par intervalle, quelle que soit la taille de la pile.

![Un scénario s’exécute toutes les minutes et importe cinq fichiers par exécution](assets/speed-scheduled-batching.gif)

Pour plus d&#39;informations sur la planification, voir [Planifier un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

## Méthodes pour ralentir ou contrôler un scénario

### Traitement séquentiel

Normalement, les travailleurs libres prennent des messages en parallèle. Un scénario basé sur webhook peut plutôt s’exécuter de manière séquentielle. Lorsque le [!UICONTROL traitement séquentiel] est activé, le scénario réserve au plus un collaborateur, de sorte qu’il fonctionne sur un message à la fois, dans l’ordre, même lorsque de nombreux collaborateurs sont libres. Avec 1 000 messages mis en file d’attente, le dernier attend les 999 qui le précèdent.

![Une grille de 1 000 points est remplie un par un pour afficher le traitement séquentiel](assets/speed-sequential-processing.gif)

Pour plus d’informations sur le paramètre , consultez [Traitement séquentiel](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing) dans l’article Configuration des paramètres de scénario.

### Traitement séquentiel

Un scénario webhook parallèle peut être trop rapide pour le système cible et un scénario séquentiel trop lent. Gardez le [!UICONTROL traitement séquentiel] activé, mais laissez chaque exécution prélever un lot de la file d’attente en définissant [!UICONTROL Nombre maximal de cycles]. Le scénario réserve toujours un programme de travail et effectue un appel à la fois, et la taille du lot définit la vitesse. Le système cible ne voit jamais plusieurs appels à la fois.

Dans l’exemple suivant, 20 messages prennent 10 secondes lorsqu’ils sont traités en parallèle avec 4 appels à la fois, 16 secondes avec un traitement par lots séquentiel de 5 et 40 secondes lorsqu’ils sont traités séquentiellement.

![20 messages traités en parallèle, un à la fois, et par lots séquentiels de cinq](assets/speed-sequential-batching.gif)

Pour plus d’informations sur le paramètre, voir [Nombre maximal de cycles](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles) dans l’article Configurer les paramètres de scénario.

### Exécutions planifiées

Les exécutions planifiées ne se chevauchent jamais. Si une exécution est toujours en cours lors de l’arrivée de la coche suivante, cette coche est ignorée. Aucune nouvelle exécution ne démarre tant que l’exécution en cours n’est pas terminée et l’exécution suivante commence à la coche suivante. Un long terme coûte des intervalles entiers.

![Une coche de planification est retardée pendant l&#39;exécution d&#39;une exécution longue](assets/speed-scheduled-runs.gif)

Pour plus d&#39;informations sur la planification, voir [Planifier un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### File d’attente équitable dans un magasin de données

Lorsque le système cible, tel qu’un DAM, accepte une écriture à la fois, l’ordre des écritures est le seul moyen de contrôler la vitesse. Lorsqu’il commence, premier sorti fait attendre un petit projet derrière toutes les ressources d’un grand projet qui est arrivé en premier. Avec un ordre équitable, les deux projets se succèdent.

Dans l’exemple suivant, le projet A comporte 1 000 ressources et le projet B en comporte 10, avec 10 secondes par écriture. Avec un premier entré, premier sorti, le projet B attend environ 2,8 heures. Avec un ordre correct, le projet B attend 3 minutes 20 secondes et le projet A est retardé de 100 secondes.

![Deux barres indiquent l&#39;ordre des écritures DAM, première entrée première sortie par rapport à un ordre correct](assets/speed-fair-order.gif)

Pour créer un ordre équitable, placez le travail dans un magasin de données et laissez un scénario séquentiel écrire l’élément avec le rang le plus bas à chaque fois.

![Un scénario d’entrée remplit un magasin de données trié et un Dispatcher écrit le rang le plus bas dans la gestion des ressources numériques](assets/speed-fair-queue-pattern.gif)

Le modèle utilise deux scénarios :

* **Scénario d’admission :** scénario rapide et séquentiel qui commence par un webhook. Il écrit un enregistrement par ressource dans le magasin de données. Il n’effectue aucun appel de gestion des ressources numériques et ne met pas en veille.
* **Scénario Dispatcher :** scénario séquentiel planifié et le seul qui écrit dans la gestion des ressources numériques. Dans chaque cycle, il effectue une recherche dans les enregistrements en attente, triés par rang, puis par arrivée, avec une limite de 1. Il marque l’enregistrement en cours, l’écrit et le marque comme terminé.

Le tour correspond au rang de l’enregistrement que le Dispatcher a pris en dernier. Un nouveau projet démarre à partir de la ronde actuelle, de sorte qu’il rejoint la rotation au lieu de sauter toute la ligne ou de la suivre. Utilisez la formule suivante pour calculer le classement de chaque enregistrement :

`rank = max(round, project's last rank) + 1`

Pour plus d&#39;informations sur la création d&#39;un magasin de données, consultez [Créer et gérer des magasins de données](/help/workfront-fusion/create-scenarios/map-data/data-stores.md). Pour plus d&#39;informations sur l&#39;ajout, la recherche et la mise à jour d&#39;enregistrements dans un magasin de données, consultez [Modules de magasin de données](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md). Pour plus d’informations sur la planification du scénario Dispatcher, voir [Planification d’un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Prend en charge

N&#39;utilisez un sommeil qu&#39;en dernier recours. Un sommeil est payé sur chaque message et retient un travailleur qui ne fait rien.

Dans un scénario séquentiel, il n’y a qu’un seul programme de travail, de sorte que chaque sommeil retarde toute la file d’attente. Dans l’exemple suivant, chaque message demande 2 secondes de travail et une mise en veille ajoute 3 secondes. Avec 1 collaborateur, 1 000 messages prennent 33 minutes sans dormir et 83 minutes avec.

![Un scénario séquentiel avec et sans module de veille](assets/speed-sleeps-sequential.gif)

Sans traitement séquentiel, les autres travailleurs continuent de travailler. Avec les mêmes 4 travailleurs, la file d’attente se vide toujours 2,5 fois plus lentement, prenant 20 minutes 50 secondes au lieu de 8 minutes 20 secondes. Chaque programme de travail en veille est également indisponible pour tous les autres scénarios de la piscine.

![Un scénario utilisant plusieurs programmes de travail avec et sans module de veille](assets/speed-sleeps-not-sequential.gif)

Pour plus d’informations sur le module Veille, voir [Veille](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep) dans l’article Modules Outils.

## Méthodes de division du travail ou d’appel d’autres scénarios

### Appeler un scénario enfant avec HTTP

Un scénario parent peut appeler un scénario enfant avec un module [!UICONTROL HTTP]. Le scénario enfant commence par un webhook personnalisé. Le fait que le parent attende ou non dépend de si l&#39;enfant se termine par un module de [!UICONTROL réponse Webhook] :

* **L&#39;enfant n&#39;a pas de module de réponse Webhook :** Le webhook répond `200 Accepted` à la fois. Le scénario parent se poursuit sans résultat tandis que le scénario enfant s’exécute seul.
* **L&#39;enfant se termine par un module de réponse Webhook :** Le module [!UICONTROL HTTP] du parent attend et obtient le résultat de l&#39;enfant. Le parent attend jusqu&#39;à 5 minutes. Après cela, généralement parce qu&#39;aucun collaborateur n&#39;était libre, il obtient `200 Accepted` et aucun résultat.

L’attente correspond à l’attente de la file d’attente de l’enfant plus le temps d’exécution de l’enfant, jusqu’à 5 minutes.

![Un scénario parent appelle un scénario enfant avec et sans module de réponse Webhook](assets/speed-http-to-child-webhook.gif)

Pour plus d’informations sur la création d’un webhook personnalisé et l’ajout d’un module de réponse Webhook, voir [Webhooks](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md). Pour plus d’informations sur la configuration du module HTTP, voir [Modules HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md). Pour plus d’informations sur le délai de réponse de webhook de 5 minutes, consultez [Mécanismes de sécurisation des performances de Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks).

### Chaîne : attendez ou tirez et oubliez

Le connecteur [!UICONTROL Chain] appelle un scénario enfant. Par défaut, le scénario parent attend et obtient la sortie de l’enfant, et l’attente n’est pas prise en compte dans le délai d’expiration de 40 minutes du parent. Avec [!UICONTROL Déclencher et oublier], le parent continue immédiatement, mais ne sait jamais si l&#39;enfant a exécuté, réussi ou échoué. [!UICONTROL Déclencher et oublier] est désactivé par défaut.

Le scénario enfant doit atteindre la [!UICONTROL réponse de retour au module parent] sur chaque itinéraire. Sinon, le parent attend éternellement.

Dans l&#39;exemple suivant, l&#39;exécution parent prend 30 secondes lorsqu&#39;elle attend l&#39;enfant et renvoie la sortie, et 10 secondes avec [!UICONTROL Fire and Forget] et aucune sortie.

![Un scénario parent en attente d&#39;un scénario enfant par rapport à un scénario « incendie et oubli »](assets/speed-chain-connector.gif)

Pour plus d&#39;informations sur le fonctionnement des scénarios chaînés, consultez [Enchaîner plusieurs scénarios ensemble](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md). Pour plus d&#39;informations sur la configuration des modules Chain, voir [Modules Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md). Pour plus d’informations sur les délais d’expiration des scénarios, consultez [Mécanismes de sécurisation des performances de Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios).

### Itérateur et agrégateur

Un itérateur transforme un tableau en lots distincts. Les modules qui suivent s’exécutent une fois par lot, l’un après l’autre, dans la même exécution sur le même programme de travail. Un agrégateur rassemble les lots en un seul, de sorte que 8 appels deviennent 1 appel en bloc ou 1 fichier.

Dans l’exemple suivant, 8 éléments prennent 16 secondes avec un appel par élément et 5 secondes avec un appel en bloc.

![Huit éléments traités avec un appel par élément et avec un agrégateur et un appel en bloc](assets/speed-iterator-and-aggregator.gif)

Pour plus d’informations, voir [Module d’itérateur](/help/workfront-fusion/references/modules/iterator-module.md) et [Module d’agrégation](/help/workfront-fusion/references/modules/aggregator-module.md).

### Évoluer vers les scénarios enfants

Un itérateur gère les éléments un par un. Au lieu de cela, envoyez chaque élément à un scénario enfant, avec [!UICONTROL Chaîne] définie sur [!UICONTROL Déclencher et Oublier] ou avec un appel HTTP à un webhook. Les travailleurs libres s&#39;occupent ensuite des enfants en parallèle. Attendre chaque enfant rend à nouveau le processus séquentiel.

Dans l’exemple suivant, 20 éléments prennent 10 secondes chacun. Un itérateur dans une exécution dure 3 minutes 20 secondes. Le feu et l&#39;oubli avec 4 travailleurs gratuits prend 51 secondes. Attendre chaque enfant prend 3 minutes 25 secondes.

![20 éléments gérés par un itérateur en une seule exécution, répartis dans les scénarios enfants et en attente de chaque enfant](assets/speed-fan-out.gif)

Pour plus d’informations sur la configuration des modules Chain et HTTP, voir [Modules Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) et [Modules HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md).

### Priorité du Webhook

Tous les scénarios d’un pool partagent une file d’attente. Lorsque de nombreuses automatisations se font concurrence pour attirer les travailleurs, un message important peut attendre derrière les autres. Donnez une priorité plus élevée à son webhook, et les employés libres passent d’abord par ses messages. Une exécution en cours n’est pas interrompue. Vous avez défini la priorité dans la colonne [!UICONTROL Priorité] de la page [!UICONTROL Webhooks]. Les administrateurs de l’équipe, les administrateurs de l’organisation et les propriétaires de l’organisation peuvent le modifier.

Dans l’exemple suivant, un programme de travail est libre et 6 messages du webhook A sont mis en file d’attente lorsqu’un message important du webhook B arrive. Chaque message prend 4 secondes. Avec la même priorité, B attend 23 secondes. Avec une priorité élevée, B attend 3 secondes.

![Un programme de travail récupère les messages de deux webhooks avec la même priorité et avec le webhook B en priorité élevée](assets/speed-webhook-priority.gif)

Pour plus d’informations sur la définition de la priorité d’un webhook, voir [Définition de la priorité d’un webhook](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority) dans l’article Modification des webhooks.

## Résumé de ce qui définit la vitesse

| Approche | Fonctionnement | Vitesse |
| --- | --- | --- |
| Travailleurs parallèles | Les scénarios partagent un pool de programmes de travail et une file d’attente, et chaque programme de travail gratuit reçoit le message suivant. Une mise en veille maintient un collaborateur occupé, elle est donc comptabilisée comme le temps par message. | Messages par seconde ≈ collaborateurs libres ÷ temps par message |
| Traitement séquentiel | Réserve au maximum un collaborateur, de sorte que les messages s’exécutent un par un, dans l’ordre. | Messages par seconde = 1 ÷ (travail + veille) |
| Traitement séquentiel | Permet de conserver un programme de travail et un appel à la fois, mais prend un lot par exécution. | Messages par seconde = taille du lot ÷ temps par exécution |
| Planning par lots | La pile peut être de n&#39;importe quelle taille. La vitesse est définie par le nombre d’éléments nécessaires à une exécution et la fréquence à laquelle elle commence. | Éléments par minute = taille du lot ÷ intervalle |
| Exécutions planifiées | Les exécutions ne se chevauchent jamais. Une coche qui arrive au cours d’une exécution est ignorée. | Une seule exécution à la fois |
| Cible à thread unique | L&#39;ordre est le seul levier. Un magasin de données et un Dispatcher séquentiel occupent le rang le plus bas en premier. | rang = max(round, dernier rang du projet) + 1 |
| HTTP vers un webhook enfant | Le parent attend la réponse de l’enfant, jusqu’à 5 minutes, uniquement si l’enfant dispose d’un module de réponse Webhook. | Attente du parent = attente de la file d’attente enfant + temps d’exécution enfant, jusqu’à 5 minutes |
| Relier | L’attente renvoie la sortie de l’enfant. Fire and Forget libère immédiatement le parent, mais masque le résultat de l&#39;enfant. | Exécution parente = propre travail + exécution enfant (attente) ou propre travail (déclencher et oublier) |
| Itérateur et agrégateur | Un itérateur exécute les modules suivants une fois par élément. Un agrégateur transforme de nombreux lots en un seul appel ou fichier. | Appels = éléments (itérateur) ou 1 (avec agrégateur) |
| Éventail | Transmet chaque élément à un scénario enfant sans attendre. | Durée ≈ articles × temps par article ÷ travailleurs libres |
| Priorité du Webhook | Les webhooks de priorité supérieure sont gérés en premier. | Priorité supérieure, prise en premier |
| Prend en charge | Payé sur chaque message, et le collaborateur ne fait rien. | Durée par message = travail + veille |
