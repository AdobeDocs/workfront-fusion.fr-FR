---
title: Affichage du tableau de bord des informations pour une organisation
description: Les administrateurs et administratrices de Fusion peuvent afficher un tableau de bord qui affiche les mesures d’exécution pour une organisation.
author: Becky
feature: Workfront Fusion
exl-id: 8f80f86a-69e5-48a1-9812-87322a4959a6
TQID: 'https://experienceleague.adobe.com/tBZCbpImQxY42gOE8e04aQwCJC8EKgrDTIAt6Sw1KaU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: b0a524e2094c407d6696011564ca1cba77f871ad
workflow-type: tm+mt
source-wordcount: '2127'
ht-degree: 3%
---
# Affichage du tableau de bord des informations pour une organisation

Le tableau de bord Fusion Insights vous permet de voir rapidement quels scénarios sont les plus exécutés, où les retards se produisent et avec quelle efficacité vos pools de salariés fonctionnent. Vous bénéficiez ainsi d’une visibilité en temps réel sur les volumes d’exécution, la profondeur de file d’attente, l’utilisation du pool et les performances au niveau du scénario.

Insights est la page de destination par défaut de Workfront Fusion. Lorsque vous ouvrez Workfront Fusion, vous accédez à Insights. Vous pouvez toujours accéder à toutes les autres zones à partir du volet de navigation de gauche.

<!-- BECKY CHECK ME: The request says Insights is the landing page for all Fusion users. The Access requirements table below says you must be a Workfront Fusion administrator for your organization. Confirm what access requirements should say now, and confirm that the widgets and the Performance widget access rules in this article are unchanged for users who are not administrators. -->

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td> <p>Workflow Adobe Workfront Automatisation et intégration d’Ultimate et d’Adobe Workfront Ultimate</p><p>Workfront Ultimate</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licences Adobe Workfront</td> 
   <td> <p>Standard</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Configurations des niveaux d’accès</td> 
   <td> 
     <p>Vous devez être administrateur ou administratrice Workfront Fusion pour votre entreprise.</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations sur le contenu de ce tableau, consultez [Conditions d’accès requises dans la documentation Workfront](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Composants du tableau de bord Insights

>[!NOTE]
>
>Les mesures sont affichées par pool de traitement. Pour afficher un autre pool de traitement, cliquez sur le champ Pool près du coin supérieur gauche du tableau de bord, puis sélectionnez le pool pour lequel vous souhaitez afficher les mesures.

<!--

>[!NOTE]
>
>Organizations can request provisioning for one additional worker pool (for a total of 2).

-->

Dans le tableau de bord Fusion Insights, vous pouvez afficher les mesures dans les zones suivantes.

### Journaux des exécutions ayant échoué

* **Journaux Des Exécutions Ayant Échoué**
Ce tableau répertorie chaque exécution de scénario d’échec ou d’avertissement dans votre organisation. Vous pouvez ainsi rechercher et résoudre les problèmes d’exécution sans quitter le tableau de bord.

### Opérations

* **Opérations de l’organisation**
Ce graphique permet d’afficher le nombre d’opérations utilisées dans votre organisation. Vous pouvez sélectionner des équipes ou des scénarios spécifiques et afficher les opérations de la dernière semaine, du dernier mois ou de la dernière année.
* **Opérations par connecteur**
Ce graphique en anneau indique les connecteurs qui exécutent la plupart des opérations de votre organisation au cours de la dernière semaine, du dernier mois ou de la dernière année. Les huit premiers connecteurs sont répertoriés individuellement, et les autres sont regroupés en **Autres**.

  Pour afficher les détails d’un connecteur, passez la souris sur sa section du graphique. Une fenêtre affiche le nom du connecteur, le nombre d’opérations et sa part dans le total des opérations.
* **Opérations par équipe**
Cette liste de classement indique les équipes qui ont effectué le plus d’opérations au cours de la dernière semaine, du dernier mois ou de la dernière année, avec la part de chaque équipe par rapport au total. Pour filtrer les autres widgets par équipe, y compris le widget **Files d’attente webhook**, cliquez sur l’équipe.
* **Principaux scénarios par opérations**
Ce graphique vous permet d’afficher les scénarios qui utilisent le plus d’opérations. Vous pouvez sélectionner des équipes spécifiques ou afficher les données du dernier jour, de la dernière semaine ou du dernier mois.
* **Stockage du magasin de données**
Ce widget indique le niveau de remplissage des entrepôts de données de votre équipe. Vous pouvez donc repérer un entrepôt qui est sur le point de manquer d’espace.

  * Le widget répertorie les entrepôts de données de l’équipe sélectionnée, le plus grand en premier, et les vides en dernier. Chaque ligne affiche le nom du magasin. Pour ouvrir le magasin, cliquez sur son nom.
  * Chaque barre indique la quantité de la propre capacité du magasin utilisée, intitulée `size / max size`. La couleur de la barre montre à quel point le magasin est plein :

    * Bleu : Le magasin est à un niveau normal.
    * Orange, avec un badge **[!UICONTROL Élevé]** : le magasin est à 50 % ou plus de sa capacité.
    * Rouge, avec une **[!UICONTROL Limite proche]** badge : le magasin est à 80 % ou plus de sa capacité.

  * Le coin supérieur droit du widget indique la quantité de stockage que l’équipe a allouée à tous ses entrepôts de données, par rapport à la limite de stockage de l’équipe. Par exemple, « 70 Mo sur 500 Mo alloués ». Si l&#39;équipe n&#39;a pas de limite, le widget affiche uniquement la quantité allouée, par exemple « 70 Mo alloués ».
  * Le widget affiche les banques de données pour une équipe à la fois. Pour choisir l’équipe, utilisez le sélecteur d’équipe dans l’en-tête Ressources . Lorsque vous cliquez sur une équipe dans le widget **Opérations par équipe**, cette équipe est également sélectionnée dans ce widget.
  * La liste charge d’autres banques de données au fur et à mesure que vous la faites défiler. Si l’équipe ne dispose d’aucun magasin de données, le widget affiche « Aucun magasin de données pour le moment ». Si le widget ne peut pas charger, il affiche « Impossible de charger le stockage du magasin de données ». Pour mettre à jour le widget, cliquez sur **[!UICONTROL Actualiser]**.

  <!-- BECKY CHECK ME: The request refers to "the team picker in the Resources header", but this article does not describe a Resources section or header. Confirm the exact name and location of that header and picker in the live UI. Also confirm whether the Refresh button in the request is the widget's own Refresh button or the page-level Refresh button described under "Refresh the Insights dashboard", and whether "the top-right corner" is the top-right corner of the widget. -->

>[!NOTE]
>
>La période sélectionnée en haut des sections Opérations s’applique à toutes les mesures de cette section.

### Ressources

>[!NOTE]
>
>Le widget affiche les Webhooks d’une équipe à la fois. Pour choisir l’équipe, utilisez le sélecteur d’équipe dans l’en-tête Ressources . Lorsque vous cliquez sur une équipe dans le widget **Opérations par équipe**, cette équipe est également sélectionnée dans ce widget.

* **Files d’attente Webhook**
Ce widget affiche les webhooks dont les événements sont en attente de traitement afin que vous puissiez repérer une liste d’attente avant que les événements ne soient retardés ou perdus.

  * Le widget répertorie uniquement les webhooks qui ont une file d’attente, la plus grande en premier. Chaque ligne affiche le nom du scénario, avec le nom du webhook en dessous. Pour ouvrir le scénario ou le webhook, cliquez sur son nom.
  * Chaque barre affiche le partage de la file d’attente par rapport à la limite de votre organisation, libellé `queued / limit – percent`. La couleur de la barre indique à quel point la file d’attente est pleine :

    * Bleu : La file d’attente est à un niveau normal.
    * Orange, avec un badge **[!UICONTROL Élevé]** : la file d’attente est à 50 % ou plus de la limite.
    * Rouge, avec un badge **[!UICONTROL Près de la limite]** : la file d’attente est à 80 % ou plus de la limite.

  * Un badge **[!UICONTROL Désactivé]** signifie que des événements sont en attente, mais rien ne les traite.
  * La liste charge d’autres Webhooks à mesure que vous faites défiler l’écran. Si aucun événement n’est en attente, le widget affiche « Aucun événement en file d’attente ». Si le widget ne peut pas charger, il affiche « Impossible de charger les files d’attente webhook ».

<!--

* **Executions waiting to be processed**
   This chart shows the number of executions waiting to be processed (also known as the execution backlog) at a given point in time. 

   A high number of executions waiting to be processed may affect performance in your Fusion instance. You will receive a notification if your execution backlog reaches 5000 executions. We recommend identifying responsible scenarios and modifying or disabling them. If the high execution backlog persists, the Fusion team will protect the performance of your Fusion instance by disabling the responsible scenarios.
* **Pool Utilization**
   This chart shows worker pool utilization over time. If this chart routinely shows worker pool utilization, you may want to assign some scenarios to another pool.

   If a pool is nearing 100% utilization, other resources that use the same pool may be delayed or disrupted. If this occurs, we recommend reassigning a high-usage scenario to another worker pool, or modifying existing scenarios to be less resource intensive.
* **Executions per scenario**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify which scenarios may be causing an execution backlog or high worker pool utilization. 
* **Duration of executions**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify scenarios that are taking longer than usual, including those affected by issues with a connected app or service.

-->

## Affichage du tableau de bord Fusion Insights

Vous pouvez ouvrir le tableau de bord Fusion Insights à partir du volet de navigation de gauche pour afficher les mesures d’exécution de l’ensemble de votre organisation, ou l’ouvrir à partir d’un scénario pour afficher le widget **[!UICONTROL Opérations d’organisation]** déjà filtré pour ce scénario et son équipe.

### Afficher le tableau de bord Fusion Insights pour l’ensemble de l’organisation

1. Dans Fusion, cliquez sur **Insights** dans le volet de navigation de gauche.

   Le tableau de bord s’ouvre. Insights s’ouvre également automatiquement lorsque vous ouvrez Workfront Fusion.

1. Pour afficher les données à un moment donné, passez la souris sur un tableau de bord et placez le curseur sur le moment voulu pour l’afficher.

   Une ligne s’affiche au-dessus de ce moment dans tous les graphiques, et une fenêtre affichant les données de ce moment s’affiche sur chaque graphique.
1. Pour afficher les données d’un scénario spécifique dans le graphique Exécutions par scénario ou Durée des exécutions, cliquez sur une barre de couleur du scénario pour lequel vous souhaitez afficher les données. Pour revenir à la vue affichant tous les scénarios, cliquez de nouveau sur le graphique.
1. Pour accéder à un scénario spécifique affiché dans le graphique Exécutions par scénario ou le graphique Durée des exécutions, faites un clic droit sur une barre de couleur du scénario et sélectionnez **Ouvrir le scénario dans un nouvel onglet**.
1. Pour développer un graphique, cliquez sur l’icône **Développer** ![icône Développer](assets/expand-icon.png) dans le coin supérieur droit de ce graphique.
1. Pour modifier la période du tableau de bord, sélectionnez le champ Période dans le coin supérieur droit du tableau de bord, puis sélectionnez une nouvelle période. La période disponible la plus longue est de 24 heures et la plus courte est de 15 minutes.
1. Pour actualiser les graphiques, cliquez sur l’icône Actualiser située en haut à droite du tableau de bord.
1. Pour afficher un autre pool de traitement, cliquez sur le champ Pool près du coin supérieur gauche du tableau de bord, puis sélectionnez le pool à afficher.

### Ouverture du tableau de bord Insights à partir d’un scénario

Vous pouvez ouvrir le tableau de bord des insights avec le widget **[!UICONTROL Opérations d’organisation]** filtré pour un scénario et une équipe spécifiques.

Pour accéder à la page Insights à partir d’un scénario :

1. Ouvrez la page de détails du scénario :

   1. Cliquez sur l’onglet **[!UICONTROL Scenario]** dans le panneau de gauche, puis sur un scénario dont vous souhaitez obtenir des détails.

      Ou

      Si vous travaillez sur le scénario dans l’éditeur de scénarios, cliquez sur la flèche de gauche ![Flèche de sortie de l’éditeur](assets/exit-editing-arrow.png) près du coin supérieur gauche de la fenêtre.
1. Cliquez sur l’onglet **Rapports** près du haut de la page.

   Le widget **[!UICONTROL Opérations de l’organisation]** s’ouvre, filtré pour ce scénario et cette équipe, et la page défile jusqu’au widget.
   Si vous avez supprimé le widget de la page, un avertissement avec un bouton **[!UICONTROL Ajouter un widget]** s’affiche à la place.

## Personnalisation du tableau de bord Insights

Vous pouvez choisir les widgets qui apparaissent dans le tableau de bord des Insights et dans quel ordre.

### Ajout, suppression ou réorganisation de widgets

1. Dans le volet de navigation de gauche, cliquez sur **Icône Insights** ![Insights](assets/insights-icon.png).
1. Cliquez sur **[!UICONTROL Personnaliser]** dans l’en-tête Insights.

   Un panneau latéral s’ouvre. Il répertorie chaque widget sous la forme d’une carte qui affiche un aperçu, le nom du widget et une description.

1. Pour afficher ou masquer un widget, cliquez sur sa carte ou cliquez sur le bouton **[!UICONTROL Ajouter un widget]** ou **[!UICONTROL Supprimer le widget]** sur la carte.

   Les widgets affichés comportent une coche.
1. Pour réorganiser les widgets, faites glisser une vignette de widget vers un nouvel emplacement dans le panneau.

   Un espace réservé en tirets et une barre de dépôt indiquent l’endroit où la carte se posera.

Les widgets ajoutés dans les versions ultérieures s’affichent automatiquement dans le panneau.

Si vous supprimez tous les widgets, la page affiche un message « Aucun widget sur cette page ».

### Modifier l’arrière-plan

La partie supérieure du tableau de bord des insights, qui affiche « Bienvenue dans Adobe Workfront Fusion » suivi de votre nom, peut utiliser l’un des huit arrière-plans dégradés.

1. Dans le volet de navigation de gauche, cliquez sur **Icône Insights** ![Insights](assets/insights-icon.png).
1. Cliquez sur **[!UICONTROL Personnaliser]** dans le coin supérieur droit de l’écran.
1. Dans la section **[!UICONTROL Arrière-plan]**, sélectionnez la mosaïque correspondant à l’arrière-plan souhaité.

   L’arrière-plan change immédiatement.

Votre arrière-plan est enregistré dans votre profil, afin de vous suivre au fil des sessions et appareils. Chaque utilisateur définit son propre arrière-plan et votre choix ne modifie pas l’arrière-plan visible par les autres utilisateurs.

## Actualiser le tableau de bord des informations

Pour recharger les données de chaque widget, cliquez sur l’icône **[!UICONTROL Actualiser]** ![icône Actualiser](assets/refresh-icon.png) en regard de **[!UICONTROL Personnaliser]**.

* Chaque widget conserve ses filtres.
* Le bouton **[!UICONTROL Actualiser]** affiche un statut En attente jusqu’à ce que tous les widgets aient terminé leur chargement.
* Les graphiques conservent le graphique précédent sous une double flèche de chargement et le journal des exécutions estompe son tableau sous une double flèche pendant le rechargement des données.
* Si une actualisation échoue, les widgets conservent leurs dernières données correctes.

## Suivez la visite guidée des insights

La première fois que vous ouvrez le tableau de bord Insights, une boîte de dialogue de bienvenue vous offre la possibilité de commencer une visite ou de l’ignorer. Insights étant désormais la première page à s’ouvrir dans Workfront Fusion, il s’agit généralement de la première page que vous voyez.

La visite met en surbrillance chaque widget, dans l’ordre enregistré, ainsi que le bouton et le panneau **[!UICONTROL Personnaliser]**, y compris les mosaïques d’arrière-plan, le bouton **[!UICONTROL Actualiser]** et le bouton **[!UICONTROL Relire la visite]** dans la barre de titre.

Pour redémarrer la visite à tout moment, cliquez sur l&#39;icône d&#39;informations de la visite ![icône d&#39;informations](assets/insights-tour-information.png) dans la barre de titre.

La visite ne commence pas lorsque vous ouvrez le tableau de bord Insights à partir d’un lien dans un scénario. Pour plus d’informations, voir [Ouvrir le tableau de bord Insights à partir d’un scénario](#open-the-insights-dashboard-from-a-scenario) dans cet article.

## Rechercher des scénarios et des équipes par ID

Dans les widgets **[!UICONTROL Opérations de l’organisation]** et **[!UICONTROL Principaux scénarios par opérations]**, les champs **[!UICONTROL Scénario]** et **[!UICONTROL Équipe]** correspondent sur l’ID ainsi que sur le nom. Chaque option affiche son identifiant sous le nom , par exemple « ID 123 ».

* Les listes chargent les 500 premiers scénarios et les 200 premières équipes. Si vous saisissez un ID qui ne figure pas dans la liste chargée, Fusion le recherche automatiquement après un court délai.
* Si vous effacez un scénario, l’équipe qui a été remplie automatiquement pour ce scénario est également effacée.

>[!NOTE]
>
>Le filtre de scénario dans le journal des exécutions ne correspond pas à l’ID .

## Utiliser le mode sombre

Le tableau de bord Insights et ses widgets suivent automatiquement les paramètres du mode sombre. Lorsque vous modifiez le paramètre, la page est immédiatement mise à jour, sans rechargement, et conserve votre état actuel. Le mode clair reste inchangé.

## Accès au widget Performances

Le widget **[!UICONTROL Performances]** est affiché uniquement pour les utilisateurs qui disposent de l’une des autorisations suivantes :

* Organisation Modifier dans l’organisation active
* Vue Organisation dans la page d’administration.

Le widget est masqué dans la page et dans le panneau **[!UICONTROL Personnaliser]** pour les autres utilisateurs. Si l’accès est accordé ultérieurement à un utilisateur, le widget revient à sa position enregistrée. L’ouverture directe de l’URL d’Insights ne contourne pas cette vérification.

## Filtrer et trier les exécutions dans le journal d’exécution

Utilisez le Journal d’exécution pour rechercher les exécutions de scénario ayant échoué ou renvoyé un avertissement dans l’ensemble de votre organisation, et réactivez tous les scénarios qui ont été automatiquement désactivés après des échecs répétés.

1. Dans le journal d’exécution, filtrez les exécutions selon l’une des méthodes suivantes :

   * [!UICONTROL Équipe]
   * [!UICONTROL Scénario]
   * [!UICONTROL Type d’exécution]
   * [!UICONTROL Période]
   * [!UICONTROL État de désactivation]
   * [!UICONTROL Message d’erreur]

   Pour la plupart des filtres, vous pouvez choisir de ne faire correspondre que les valeurs sélectionnées ou tout le reste, à l’exception de celles-ci.

1. Cliquez sur une exécution pour afficher plus de détails sur son erreur.
1. Pour obtenir une explication en langage clair d’une erreur, pointez sur l’exécution ayant échoué et cliquez sur **[!UICONTROL Expliquer]**. Pour plus d’informations, voir [Expliquer une erreur de scénario avec l’IA](/help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md).
1. Pour réactiver un ou plusieurs scénarios automatiquement désactivés après des échecs répétés, sélectionnez les exécutions, puis cliquez sur **Activer**.

   >[!NOTE]
   >
   >Avant de réactiver un scénario, recherchez la cause de ses échecs, tels que des informations d’identification expirées ou un problème de connecteur, afin que le scénario n’échoue pas immédiatement à nouveau.
