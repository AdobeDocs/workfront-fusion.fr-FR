---
title: Éditeur de scénarios
description: L’éditeur de scénario vous permet de créer et de modifier des scénarios dans une interface visuelle.
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '3658'
ht-degree: 9%
---
# Éditeur de scénarios

L’éditeur de scénario vous permet de créer et de modifier des scénarios dans une interface visuelle.

La nouvelle expérience de l’éditeur de scénarios :

![Nouvel éditeur de scénario](assets/scenario-editor-new.png)

Expérience de l’éditeur de scénario classique

![Éditeur de scénarios](assets/scenario-editor.jpg)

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

Pour plus d’informations sur le contenu de ce tableau, consultez [Conditions d’accès requises dans la documentation Workfront](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Expériences nouvelles et classiques

Workfront Fusion effectue la transition de l’éditeur de scénarios vers une nouvelle expérience . Au cours de cette transition, les expériences classique et nouvelle sont disponibles et vous pouvez basculer entre elles à tout moment. Nous vous recommandons d’utiliser la nouvelle expérience .

La nouvelle expérience comprend les éléments suivants :

* Zone de travail repensée, avec des modules de style carte, un écran et des commandes de zoom.
* Nouveaux contrôles de l’éditeur de scénarios, notamment Rechercher et remplacer, Fragments de code et Annuler/rétablir.
* Bouton Demander à l’IA .
* Sélecteur de connecteur mis à jour avec navigation par catégorie et possibilité de marquer les favoris en ligne.
* Mode sombre qui suit votre paramètre d’apparence.
* les paramètres Designer qui vous permettent de personnaliser l’arrière-plan de la zone de travail, le style du lien, la taille du texte, etc.
* Votre propre mise en page d’un scénario, que vous pouvez organiser sans modifier le scénario pour les autres utilisateurs.
* Favoris que vous pouvez démarrer dans le navigateur de module.
* Remarques que vous pouvez ajouter n’importe où sur la zone de travail.
* La possibilité de plier un routeur pour masquer ses itinéraires.
* [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md), un panneau qui affiche l’exécution d’un scénario.
* Plusieurs outils de développement sont désormais intégrés à l’éditeur de scénarios.
* Journaux de débogage temporaires, que vous pouvez activer dans les paramètres du scénario.
* Recherche de noms de module, de valeurs mappées, de paramètres de module, de conditions de filtrage et de raccourcis clavier pour les actions courantes du panneau.

Pour basculer entre les expériences classiques et les nouvelles expériences :

1. Dans l’éditeur de scénarios, recherchez le bouton bascule **[!UICONTROL Essayer la nouvelle conception]** dans le coin supérieur droit.
1. Cliquez sur le bouton pour passer à la nouvelle expérience.
1. Pour revenir à l’expérience classique, cliquez de nouveau sur le bouton (bascule).

Le scénario se recharge lorsque vous basculez. Votre choix est enregistré pour votre utilisateur, il ne modifie donc pas l’expérience que voient vos coéquipiers. Le changement ne modifie pas le scénario lui-même.

Si vous ne voyez pas le bouton (bascule), il se peut que la nouvelle expérience ne soit pas encore disponible pour votre organisation. Contactez votre administrateur Workfront Fusion.

## Utiliser l’éditeur de scénarios dans la nouvelle expérience (recommandé)

* [Ouvrez l’éditeur de scénarios et ajoutez un module :](#open-the-scenario-editor-and-add-a-module)
* [Actions disponibles dans l’éditeur de scénario](#available-scenario-editor-actions)

### Ouvrez l’éditeur de scénarios et ajoutez un module :

1. Cliquez sur l’icône **[!UICONTROL Scénarios]** ![Scénarios](assets/scenarios-icon.png) dans le panneau de gauche.
1. Cliquez sur le module d’espace réservé pour ouvrir la liste des applications et services.
1. Select l’application ou le service avec lequel vous souhaitez commencer :

   * Parcourez les ressources par catégorie à l’aide du panneau de gauche ([!UICONTROL Favoris], [!UICONTROL Toutes les applications], [!UICONTROL Adobe Workfront], [!UICONTROL Adobe Firefly Services], [!UICONTROL Adobe Creative &amp; Content], [!UICONTROL Adobe Cloud Services], [!UICONTROL IA générative] ou [!UICONTROL intégré]).
   * Saisissez un terme dans la zone de recherche pour filtrer la liste.
   * Pour ajouter un connecteur à vos favoris, pointez sur le connecteur, puis cliquez sur l’icône en forme d’étoile à côté du connecteur.

   Pour obtenir des informations détaillées sur la configuration d&#39;un module, consultez [Configurer un module](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Actions disponibles dans l’éditeur de scénario

* [Modifier les actions](#editing-actions)
* [Planification](#scheduling)
* [Commandes](#controls)
* [Outils](#tools)
* [Favoris](#favorites)
* [Demander à l’IA](#ask-ai)
* [Navigation dans la zone de travail](#canvas-navigation)
* [Affichage de la zone de travail](#canvas-display)
* [Paramètres de Designer](#designer-settings)
* [Votre propre disposition d’un scénario](#your-own-layout-of-a-scenario)
* [Raccourcis clavier](#keyboard-shortcuts)

#### Modifier les actions

Ces actions sont disponibles dans la partie supérieure de l’écran, plutôt que dans la barre d’outils inférieure.

![Haut de l&#39;écran](assets/top-bar-new.png)

| Action | Détails |
| ---------- | ---------- |
| Nom du scénario | Le nom du scénario s’affiche dans le coin supérieur gauche de l’écran. Pour renommer le scénario, cliquez sur son nom et saisissez-en un nouveau. |
| Vue compacte | Activez/désactivez une vue dans laquelle les modules de la zone de travail rétrécissent en petites mosaïques, la grille se resserre et les longs noms de module s’encapsulent au lieu d’être coupés. Le changement de vue ne recharge pas le scénario. Votre choix de vue compacte est enregistré uniquement pour vous. Pour plus d&#39;informations, consultez [Votre propre mise en page d&#39;un scénario](#your-own-layout-of-a-scenario). |
| Paramètres de Designer | Ouvrez le panneau Paramètres de Designer pour personnaliser l’aspect de la zone de travail et la disposition des scénarios. Pour plus d&#39;informations, voir [Paramètres Designer](#designer-settings). L’icône d’engrenage se trouve en regard du bouton bascule **[!UICONTROL Vue compacte]**. |
| Commentaires | Envoyez vos commentaires sur la nouvelle expérience. Ce bouton se trouve dans le coin supérieur droit de l’éditeur de scénarios, à côté du bouton (bascule) Affichage compact . |
| Annuler </br>![Icône Annuler](assets/undo-icon.png) | Annulez les actions les plus récentes, en commençant par la plus récente. Vous ne pouvez annuler que des actions de la session en cours. |
| Icône Rétablir </br>![Rétablir](assets/redo-icon.png) | Rétablir les actions récentes. Vous ne pouvez rétablir que les actions de la session en cours. |
| Historique </br>![Icône Modifier l’historique](assets/edit-history-icon.png) | Affichez l’historique des modifications apportées au cours de cette session. Vous pouvez également annuler toutes les modifications de session. |

#### Planification

![panneau de planification](assets/new-scheduling-area.png)

| Action | Détails |
| ---------- | ---------- |
| Exécuter une fois | Exécuter une fois est réservé à l’icône dans la nouvelle conception. Pointez sur l’icône pour afficher l’info-bulle **[!UICONTROL Exécuter une fois]**. Ici, vous pouvez tester le scénario et vérifier qu’il s’exécute comme prévu avant de l’activer |
| Bouton Activation | Activez ou désactivez votre scénario. Une fois activé, le scénario s’exécute selon son planning. |
| Planifier le scénario | Par défaut, un scénario avec un déclencheur d’interrogation s’exécute toutes les 15 minutes. Vous pouvez modifier ce paramètre en définissant le moment et la fréquence d’exécution d’un scénario activé. Les scénarios de fusion interrogés peuvent être planifiés pour s’exécuter aussi souvent que toutes les 5 minutes. Pour plus d&#39;informations, voir [Planifier un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Commandes

Vous devrez peut-être cliquer sur l&#39;icône des trois points dans la zone Contrôles pour afficher certains de ces contrôles.

![panneau de contrôles](assets/controls-new.png)

| Action | Détails |
| ---------- | ---------- |
| Enregistrez. <p>![Icône Enregistrer](assets/save-icon-new.png)</p> | <p>Après avoir enregistré votre scénario, une nouvelle version est disponible dans le menu à trois points si vous avez besoin d’y accéder ultérieurement. Les versions de scénario enregistrées précédemment sont disponibles pendant 60 jours après la création de la version de scénario suivante. </p><p>Pour conserver l’historique des versions du scénario au-delà de 60 jours à des fins d’audit, nous vous recommandons d’enregistrer et d’archiver un plan directeur du scénario à un autre emplacement.</p> |
| Paramètres du scénario <p>![Icône des paramètres du scénario](assets/scenario-settings-icon-new.png)</p> | Le panneau des paramètres du scénario contient des paramètres avancés pour le scénario. Pour plus d&#39;informations sur les paramètres disponibles, voir [Configurer les paramètres de scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). Les détails de la requête et de la réponse ne sont pas conservés pour chaque exécution. Pour les collecter pour les exécutions régulières du scénario, activez les journaux de débogage temporaires. Pour plus d&#39;informations, voir [Journaux de débogage temporaires](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs). |
| Notes <p>![Icône Notes](assets/notes-icon-new.png)</p> | Prenez des notes sur le scénario. Les autres utilisateurs peuvent afficher ces notes lorsqu’ils se trouvent dans le scénario. Dans la nouvelle expérience , vous pouvez placer une note n’importe où sur la zone de travail et utiliser ce bouton pour afficher ou masquer toutes les notes. Pour plus d&#39;informations, voir [Ajouter des notes à un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md). |
| Auto-align <p>![Icône d’alignement automatique](assets/auto-align-icon-new.png)</p> | Alignement automatique des modules dans votre scénario. L’espacement est défini par le paramètre **[!UICONTROL Espacement pour l’alignement automatique]** dans les [paramètres de Designer](#designer-settings). L’alignement automatique ne modifie que votre propre disposition, et non celle visible par les autres utilisateurs. Pour plus d&#39;informations, consultez [Votre propre mise en page d&#39;un scénario](#your-own-layout-of-a-scenario). |
| Rechercher <p>![Icône de recherche](assets/search-modules-icon-new.png)</p> | Ouvrir la recherche (appuyez sur **Ctrl + K** sous Windows ou **⌘K** sous Mac). La recherche trouve les modules par nom ou par ID. Il trouve également chaque valeur mappée, chaque paramètre de module et chaque condition de filtre dans le scénario. Chaque résultat indique où la correspondance a été trouvée, par exemple _Mappeur · ID d’approbation_, avec le texte correspondant mis en surbrillance. Les filtres sont répertoriés dans leur propre section. Pour rechercher chaque emplacement qui utilise une valeur, collez une référence telle que `{{1.name}}`. La recherche trouve exactement cette référence, mais pas `{{21.name}}` ni `{{1.names}}`. Cliquez sur un résultat pour ouvrir le module ou le filtre. Le champ correspondant est brièvement mis en surbrillance et fait défiler l’affichage. Lorsque vous passez d’un résultat de filtre à l’autre à l’aide des touches fléchées, la zone de travail affiche le filtre et les deux modules qu’il connecte. <!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| Recherche et remplacement <p>![Icône Rechercher et remplacer](assets/find-and-replace-icon-new.png)</p> | <p>Recherchez et remplacez des variables, des sources de valeurs mappées ou des connexions dans les modules du scénario. Utilisez les onglets pour :</p><ul><li>Remplacez une variable mappée sur l’ensemble du scénario ou dans un seul module.</li><li>Remapper des références d’un module source à un autre.</li><li>Copiez une connexion vers un ou tous les modules compatibles depuis la même application.</li></ul><p>Le panneau prévisualise les modules qui seront affectés avant d’effectuer la modification. Select une ligne dans l’aperçu pour accéder à ce module sur la zone de travail.</p> <p>Pour plus d&#39;informations, voir [Rechercher et remplacer des variables, des sources et des connexions dans un scénario](/help/workfront-fusion/manage-scenarios/find-and-replace.md).</p> |
| Extraits de code <p>![Icône Fragments de code](assets/snippets-icon-new.png)</p> | <p>Les fragments de code sont des sections de scénario qui sont enregistrées en tant qu’unité. Pour en créer un, sélectionnez des modules et enregistrez-les en tant que fragment de code. Dans le panneau Fragments de code, vous pouvez rechercher, baliser, prévisualiser, épingler, trier, faire glisser et déposer des fragments de code, puis les importer et les exporter. Vous pouvez partager des fragments de code avec des équipes ou des organisations, ou en envoyer une copie directement à un autre utilisateur. Les extraits partagés s’affichent dans leur propre onglet.</p> <p>Pour plus d&#39;informations, voir [Enregistrer et réutiliser des sections de scénario avec des fragments de code](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md).</p> |
| Expliquer le flux <p>![Icône Expliquer le flux](assets/explain-flow-icon-new.png)</p> | Affichez une animation où des points mobiles montrent le flux des données dans le scénario. |
| Exporter le plan directeur <p>![Icône Exporter le plan directeur](assets/export-blueprint-icon-new.png)</p> | Exporte un plan directeur du scénario actuel. Pour plus d&#39;informations, voir [Copier des modules ou des scénarios](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| Exporter en tant que modèle découplé <p>![Icône Exporter en tant que modèle découplé](assets/export-as-headless-template-icon-new.png)</p> | Exportez le scénario en tant que modèle découplé. |
| Importer le plan directeur <p>![Icône Importer un plan directeur](assets/import-blueprint-icon-new.png)</p> | Importez un plan directeur de scénario précédemment exporté. Pour plus d&#39;informations, voir [Copier des modules ou des scénarios](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| DevTool <p>![Icône DevTool](assets/devtool-icon-new.png)</p> | À l’aide de l’outil de développement, vous pouvez vérifier toutes les exécutions manuelles de votre scénario, passer en revue toutes les opérations effectuées et afficher les détails de chaque appel API effectué. Vous pouvez voir quel module, quelle opération ou quelle réponse unique a provoqué l’erreur et utiliser ces connaissances pour affiner votre scénario. Pour plus d&#39;informations, voir [Déboguer un scénario](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Versions précédentes <p>![Icône de la version précédente](assets/previous-version-icon-new.png)</p> | Affichez les versions précédentes de ce scénario. Pour plus d&#39;informations, voir [Afficher et gérer les versions de scénario](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md). |

#### Outils

![panneau outils](assets/tools-new.png)

| Action | Détails |
| ---------- | ---------- |
| Contrôle de flux | Configurez les paramètres pour contrôler le flux de données dans le scénario. Pour plus d&#39;informations, voir [Contrôle de flux](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Outils | La section Outils contient plusieurs modules utiles qui peuvent améliorer vos scénarios. Pour plus d&#39;informations, voir [Outils](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Analyseur de texte | Utilisez l’outil d’analyse de texte pour analyser le texte à utiliser dans d’autres modules de scénario. Pour plus d&#39;informations, voir [Analyseur de texte](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favoris

![Panneau Favoris](assets/favorites-new.png)

Vous pouvez utiliser les Favoris pour accéder rapidement aux applications que vous utilisez souvent.

Pour démarrer une application :

1. Cliquez avec le bouton droit sur une zone vide de la zone de travail et sélectionnez **[!UICONTROL Ajouter un module]** pour ouvrir l’explorateur de modules.
1. Select l’étoile en regard du nom de l’application.

   Les applications démarrées apparaissent dans la liste **[!UICONTROL Favoris]** en haut du navigateur de module et dans la section **[!UICONTROL Favoris]** de la barre d’outils inférieure.

Pour supprimer une application de vos favoris, sélectionnez à nouveau son étoile.

| Action | Détails |
| ---------- | ---------- |
| Vos applications préférées | Les applications que vous avez démarrées sont affichées ici. |
| Icône Ajouter un favori | Cliquez sur cette icône pour sélectionner une autre application à ajouter à la section des favoris. |
| Icône Débordement | Si la barre d’outils contient plus de favoris que nécessaire, une icône de débordement (trois points) s’affiche pour vous permettre d’accéder au reste. |

Gardez à l’esprit les points suivants :

* Vous disposez d’une liste de favoris pour toutes vos organisations. Il vous suit sur les navigateurs et les appareils.
* Vous pouvez lancer des outils intégrés tels que le contrôle de flux et les outils. Ils apparaissent dans la liste **[!UICONTROL Favoris]** du navigateur de modules. La barre d’outils comporte déjà des boutons.
* Une application personnalisée qui n’existe que dans une seule organisation apparaît dans vos favoris uniquement dans cette organisation.
* Vos favoris commencent vides. Les favoris que vous avez marqués avant cette modification n’ont pas été transférés.

#### Demander à l’IA

![Bouton Demander l’IA](assets/ask-ai-new.png)

Cliquez sur **Demander à l’IA** pour ouvrir l’assistant d’IA Adobe. Selon les paramètres d’IA de votre entreprise, cette option peut ne pas être disponible.

#### Navigation dans la zone de travail

![Contrôles de navigation de la zone de travail](assets/canvas-navigation-new.png)

| Action | Détails |
| ---------- | ---------- |
| Zoom avant/zoom arrière | Zoom avant ou arrière sur la vue de la zone de travail. |
| Focus | Revenez à une vue qui correspond à l’ensemble de votre scénario à l’écran. |
| Minimal | Affichez un aperçu miniature de l’ensemble du scénario. La miniature affiche votre fenêtre d’affichage actuelle. Cliquez dedans ou cliquez et faites glisser pour vous déplacer autour de la zone de travail. |

#### Affichage de la zone de travail

La nouvelle zone de travail modifie également l’aspect des scénarios au fur et à mesure que vous travaillez.

| Fonctionnalité | Détails |
| ---------- | ---------- |
| Cartes de module | Chaque module est une carte horizontale qui affiche l’icône de l’application, le nom, la description et l’ID du module. Les routeurs s&#39;affichent sous la forme d&#39;une mosaïque de branche compacte et les directives sous la forme de petites cartes d&#39;accentuation. |
| Liens | Les liens entre les modules sont courbes et se terminent par des pointes de flèche indiquant la direction. Les liens du gestionnaire d’erreurs sont en tirets. |
| Statut du module | Les indicateurs verts, jaunes et rouges indiquent le statut de chaque module. |
| Zoom sur les détails | Les détails de la carte s’affichent lorsque vous effectuez un zoom avant. Lorsque vous effectuez un zoom arrière, les modules se simplifient en icônes afin que vous puissiez toujours voir l’ensemble du scénario. |
| Replier un routeur | En mode d&#39;édition, vous pouvez plier un routeur pour masquer ses itinéraires. Pour plus d&#39;informations, voir [Plier un routeur](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router). |
| Mode sombre | La zone de travail suit votre paramètre d’aspect sombre sous vos préférences Adobe, y compris les cartes de module, les liens, les panneaux, les commandes et les informations de statut. |
| Ouvrir le module ou le filtre | Lorsque vous ouvrez un module, la zone de travail ne se déplace plus. Au lieu de cela, le module obtient un contour en tirets mobiles. Lorsque vous ouvrez un filtre, son libellé sur la connexion obtient la même composition. La couleur du contour correspond à la couleur du module et s’ajuste automatiquement afin qu’il reste visible en mode clair et sombre. |
| Panneau de droite | La configuration du module, l’inspection du module, l’explorateur de modules, la recherche et le remplacement, les fragments de code, le [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md), ainsi que les détails de requête et de réponse s’ouvrent dans le même panneau sur le côté droit de la zone de travail. </br>Pour redimensionner le panneau, faites glisser son bord gauche pour l&#39;élargir ou le réduire, ou double-cliquez sur le bord pour revenir à la largeur par défaut. Votre largeur est mémorisée, y compris lorsque vous vous connectez à partir d’un autre navigateur. Sur un écran plus petit, le panneau s’adapte automatiquement à la fenêtre. Lorsqu’un panneau est agrandi, vous ne pouvez pas modifier sa largeur. |

#### Paramètres de Designer

Les paramètres de Designer modifient l’aspect et le comportement du nouvel éditeur de scénarios. Vos paramètres sont enregistrés pour votre utilisateur et s’appliquent à chaque scénario. Ils vous suivent sur les navigateurs et les appareils. Ils ne changent jamais un scénario ou ce que vos coéquipiers voient. Les paramètres sont également disponibles lorsque vous affichez une exécution dans Historique et dans Exécutions incomplètes.

Pour afficher les paramètres de Designer, cliquez sur le bouton d&#39;engrenage en regard de **[!UICONTROL Vue compacte]**.

![Icône des paramètres de Designer](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>Si ce bouton ne s’affiche pas, cela signifie que votre entreprise n’a pas activé cette fonctionnalité.

Paramètres de la zone de travail :

| Paramètre | Détails |
| ---------- | ---------- |
| [!UICONTROL Motif d’arrière-plan] | Points Select, grille ou aucun motif. |
| [!UICONTROL Couleur d’arrière-plan] | Select le gris par défaut, l&#39;une des sept couleurs affichées sous forme de cercles ou la **[!UICONTROL couleur personnalisée]**. Workfront Fusion utilise une teinte claire ou sombre de la couleur pour la lisibilité. |
| [!UICONTROL Teinte d&#39;arrière-plan] | Select **[!UICONTROL Subtile]**, **[!UICONTROL Normale]** ou **[!UICONTROL Forte]**. |
| [!UICONTROL Contraste élevé] | Activez cette option pour augmenter le contraste de la zone de travail. |
| [!UICONTROL Minimap] | Affichez ou masquez la zone minimale dans le coin inférieur droit de la zone de travail. |
| [!UICONTROL Accrocher à la grille lors du déplacement] | Alignez les modules sur la grille lorsque vous les faites glisser. Cela nécessite un motif d’arrière-plan de point ou de grille. |
| [!UICONTROL Afficher les ID de module] | Affichez l’identifiant de chaque module sur la zone de travail. |

Paramètres de mise en page :

| Paramètre | Détails |
| ---------- | ---------- |
| [!UICONTROL Espacement pour l&#39;alignement automatique] | Select **[!UICONTROL Serré]**, **[!UICONTROL Normal]** ou **[!UICONTROL Loose]**. Lorsque vous effectuez des modifications, la zone de travail se réorganise immédiatement. Sinon, l’espacement s’applique la prochaine fois que vous alignez automatiquement. |
| [!UICONTROL Style du lien] | <p>Select **[!UICONTROL Courbée]** ou **[!UICONTROL Droite]**. Les liens droits ont des coins arrondis.</p><p>Ce paramètre n’est pas affiché dans l’expérience de marque EMS, où les liens s’affichent sous la forme d’une ligne de points.</p> |
| [!UICONTROL Taille du texte] | Select **[!UICONTROL Petit]**, **[!UICONTROL Régulier]** ou **[!UICONTROL Grand]**. |

Pour rétablir tous les paramètres à leurs valeurs d’origine, cliquez sur **[!UICONTROL Réinitialiser aux valeurs par défaut]** au bas des paramètres de Designer.

#### Votre propre disposition d’un scénario

Dans la nouvelle expérience , la manière dont vous disposez un scénario n’est enregistrée que pour vous. Les actions suivantes ne modifient que votre propre disposition :

* Déplacement de modules
* Alignement automatique
* Activation ou désactivation de la vue compacte
* Routeurs pliants ou dépliants

Ces modifications sont enregistrées automatiquement. Elles ne sont pas comptabilisées comme une modification du scénario, elles n’affichent pas d’avertissement de modifications non enregistrées et ne créent pas de nouvelle version du scénario. L’ajout, la suppression et la configuration de modules modifient toujours le scénario pour tout le monde.

Gardez à l’esprit les points suivants :

* Les options Annuler et Rétablir s’appliquent aux modifications apportées au scénario, et non au déplacement de modules.
* Si vous avez un accès en lecture seule à un scénario, vous pouvez tout de même activer ou désactiver la vue compacte et plier les routeurs pour vous-même. Vous avez besoin d’un accès en modification pour déplacer les modules.
* L’historique et les exécutions incomplètes affichent votre disposition du scénario.
* Un scénario s’ouvre à nouveau au niveau du zoom et à l’endroit où vous l’avez laissé, dans le même navigateur.

##### Partager votre disposition

La section **[!UICONTROL Ma disposition]** des paramètres de Designer propose les options suivantes :

| Option | Détails |
| ---------- | ---------- |
| [!UICONTROL En faire la disposition par défaut] | Enregistre votre disposition en tant que disposition par défaut du scénario, que les utilisateurs verront jusqu’à ce qu’ils organisent eux-mêmes le scénario. Cela permet également d’enregistrer le scénario. Vous devez modifier l’accès au scénario. |
| [!UICONTROL Réinitialiser à la disposition partagée] | Ignore votre disposition et affiche la disposition par défaut du scénario. Cette option s’affiche uniquement après avoir organisé le scénario vous-même. |

##### Propriétaire de la disposition par défaut

L&#39;utilisateur qui a sélectionné le plus récemment **[!UICONTROL Définir comme disposition par défaut]** possède la disposition par défaut. Il s’agit généralement de l’utilisateur qui a créé le scénario. Lorsque le propriétaire déplace des modules, la mise en page par défaut change pour tout le monde. La section **[!UICONTROL Ma disposition]** indique au propriétaire : « Vous avez défini la disposition par défaut de ce scénario, de sorte que vos modifications la mettent à jour pour tout le monde. »

L’expérience classique affiche toujours la mise en page par défaut.

#### Raccourcis clavier

Ces raccourcis vous permettent de travailler dans les panneaux sans déplacer la souris.

| Raccourci (Mac / Windows) | Fonctionnement |
| ---------- | ---------- |
| **⌘Entrée** / **Ctrl + Entrée** | Confirme l’ouverture du panneau (identique à **OK**). Fonctionne en tapant. Si aucun panneau n’est ouvert, exécute le scénario une fois. |
| **Échap** | Ferme le panneau ouvert sans enregistrer. Si le panneau de mappage est ouvert, ferme uniquement ce panneau. |
| **⌥←** / **⌥→** (Mac), **Alt + ←** / **Alt + →** (Windows) | Confirme l’utilisation du panneau et ouvre le module précédent ou suivant. Également disponible sous la forme des boutons **‹ ›** dans l’en-tête du panneau. Fonctionne lorsque le curseur ne se trouve pas dans un champ de texte. |
| **⌘Maj + Entrée** / **Ctrl + Maj + Entrée** | Confirme l’ouverture du panneau et exécute le scénario une fois. Rien ne s’exécute si le panneau comporte des erreurs. |
| **⌘K** / **Ctrl + K** | Ouvre la recherche. |
| **?** | Affiche la liste de tous les raccourcis du concepteur de scénarios. Également disponible à partir du menu à trois points, sous **Raccourcis clavier**. |

* Des panneaux larges affichent un rappel des raccourcis confirmer et annuler en bas.
* Les boutons **Exécuter une fois** et **Enregistrer** affichent leurs raccourcis dans leurs infobulles.
* Lorsque vous passez au module suivant ou précédent et qu’il est masqué derrière le panneau ou hors de l’écran, la zone de travail se déplace juste assez pour l’afficher.

## Utilisation de l’éditeur de scénarios dans l’expérience classique

* [Ouvrez l’éditeur de scénarios et ajoutez un module : (Classique)](#open-the-scenario-editor-and-add-a-module-classic)
* [Actions de l’éditeur de scénarios disponibles (Classique)](#available-scenario-editor-actions-classic)

### Ouvrez l’éditeur de scénarios et ajoutez un module : (Classique)

1. Cliquez sur l’icône **[!UICONTROL Scénarios]** ![Scénarios](assets/scenarios-icon.png) dans le panneau de gauche.
1. Cliquez sur l&#39;icône de point d&#39;interrogation ![icône de question](assets/question-mark-full-size.png), puis recherchez et cliquez sur l&#39;application ou le service avec lequel vous souhaitez commencer. Pour obtenir des informations détaillées sur la configuration d&#39;un module, consultez [Configurer un module](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Actions de l’éditeur de scénarios disponibles (Classique)

* [Exécuter le scénario (classique)](#run-your-scenario-classic)
* [Planification (Classique)](#scheduling-classic)
* [Commandes (Classique)](#controls-classic)
* [Outils (Classique)](#tools-classic)
* [Favoris (Classique)](#favorites-classic)

#### Exécuter le scénario (classique)

![bouton exécuter le scénario](assets/run-your-scenario.png)

| Action | Détails |
|----------|----------|
| Tester le scénario | Vérifiez que le scénario s’exécute comme prévu avant de l’activer. Une fois activé, le scénario s’exécute selon son planning. Si tout ne s’exécute pas comme prévu, consultez [Ajouter la gestion des erreurs](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md) pour savoir comment gérer les erreurs. |

#### Planification (Classique)

![panneau de planification](assets/scheduling-scenario-editor.png)

| Action | Détails |
| ---------- | ---------- |
| Planifier le scénario | Par défaut, un scénario s’exécute toutes les 15 minutes. Vous pouvez modifier ce paramètre en définissant le moment et la fréquence d’exécution d’un scénario activé. Vous pouvez planifier les scénarios Fusion pour qu’ils s’exécutent toutes les 5 minutes. Pour plus d&#39;informations, voir [Planifier un scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Commandes (Classique)

Vous devrez peut-être cliquer sur l&#39;icône des trois points dans la zone Contrôles pour afficher certains de ces contrôles.

![panneau de contrôles](assets/controls-editor-scenario.png)

| Action | Détails |
| ---------- | ---------- |
| Enregistrez. <p>![Icône Enregistrer](assets/save-icon.png)</p> | <p>Après avoir enregistré votre scénario, une nouvelle version est disponible dans le menu à trois points si vous avez besoin d’y accéder ultérieurement. Les versions de scénario enregistrées précédemment sont disponibles pendant 60 jours après la création de la version de scénario suivante. </p><p>Pour conserver l’historique des versions du scénario au-delà de 60 jours à des fins d’audit, nous vous recommandons d’enregistrer et d’archiver un plan directeur du scénario à un autre emplacement.</p> |
| Paramètres du scénario <p>![Icône des paramètres du scénario](assets/scenario-settings-icon.png)</p> | Le panneau des paramètres du scénario contient des paramètres avancés pour le scénario. Pour plus d&#39;informations sur les paramètres disponibles, voir [Configurer les paramètres de scénario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). |
| Notes  <p>![Icône Notes](assets/notes-icon.png)</p> | Prenez des notes sur le scénario. Les autres utilisateurs peuvent afficher ces notes lorsqu’ils se trouvent dans le scénario. |
| Auto-align <p>![Icône d’alignement automatique](assets/auto-align-icon.png)</p> | Alignement automatique des modules dans votre scénario. |
| Modules de recherche <p>![Rechercher des modules](assets/search-modules-icon.png)  </p> | Saisissez un terme de recherche pour localiser un module, puis cliquez sur les résultats de la recherche pour accéder à ce module. Vous pouvez effectuer une recherche par nom de module, ID, type ou application. |
| Expliquer le flux  <p>![Icône Expliquer le flux](assets/explain-flow-icon.png) </p> | Affichez une animation où des points mobiles montrent le flux des données dans le scénario. |
| DevTool <p>![Icône DevTool](assets/devtool-icon.png)</p> | À l’aide de l’outil de développement, vous pouvez vérifier toutes les exécutions manuelles de votre scénario, passer en revue toutes les opérations effectuées et afficher les détails de chaque appel API effectué. Vous pouvez voir quel module, quelle opération ou quelle réponse unique a provoqué l’erreur et utiliser ces connaissances pour affiner votre scénario. Pour plus d&#39;informations, voir [Déboguer un scénario](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Exporter le plan directeur  <p>![Icône Exporter le plan directeur](assets/export-blueprint-icon.png) </p> | Exporte un plan directeur du scénario actuel. |
| Exporter en tant que modèle découplé  <p>![Icône Exporter en tant que modèle découplé](assets/export-as-headless-template-icon.png) </p> | Exportez le scénario en tant que modèle découplé. |
| Importer le plan directeur  <p>![Icône Importer un plan directeur](assets/import-blueprint-icon.png) </p> | Importez un plan directeur de scénario précédemment exporté. |
| Version précédente  <p>![Icône de la version précédente](assets//previous-version-icon.png) </p> | Affichez les versions précédentes de ce scénario. |

#### Outils (Classique)

![panneau outils](assets/tools-scenario-editor.png)

| Action | Détails |
| ---------- | ---------- |
| Contrôle de flux | Configurez les paramètres pour contrôler le flux de données. Pour plus d&#39;informations, voir [Contrôle de flux](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Outils | La section Outils contient plusieurs modules utiles qui peuvent améliorer vos scénarios. Pour plus d&#39;informations, voir [Outils](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Analyseur de texte | Utilisez l’outil d’analyse de texte pour analyser le texte à utiliser dans d’autres modules de scénario. L’analyseur de texte ne nécessite pas de connexion. Pour plus d&#39;informations, voir [Analyseur de texte](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favoris (Classique)

![Panneau Favoris](assets/favorites-scenario-editor.png)

Vous pouvez utiliser l’icône Favoris pour ajouter des modules que vous utilisez souvent.

