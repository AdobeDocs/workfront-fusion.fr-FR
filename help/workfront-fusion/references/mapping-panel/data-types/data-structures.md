---
title: Structures de données
description: Une structure de données est un document qui décrit en détail le format des données transférées vers Adobe Workfront Fusion. Sur la base de ce document, l’éditeur de scénario peut déterminer quel module renvoie ou reçoit quel type de données. Les structures de données sont généralement utilisées pour sérialiser ou analyser des formats de données tels que JSON, XML, CSV, etc
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 29%
---
# Structures de données

Une structure de données est un document ou un motif qui décrit en détail le format des données traitées dans Adobe Workfront Fusion. Sur la base de ce document, l’éditeur de scénario peut déterminer quel module renvoie ou reçoit quel type de données. Les structures de données sont généralement utilisées pour sérialiser ou analyser des formats de données tels que JSON, XML, CSV, etc

Vous pouvez créer une structure de données à partir de la page Structures de données ou dans les paramètres du module qui nécessite une spécification de structure de données.

Les types de données pris en charge sont décrits dans l’article [Types de données](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md).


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
   <p>Si votre organisation dispose d’un package Workfront Select ou Prime qui n’inclut pas l’automatisation et l’intégration de Workfront, elle doit acquérir Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Pour plus d’informations sur le contenu de ce tableau, consultez [Conditions d’accès requises dans la documentation Workfront](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Affichage et gestion des structures de données

La page Structures de données répertorie les structures de données détenues par votre équipe. Pour chaque structure, la liste affiche le nom de la structure, son identifiant et si le mode Strict est activé.

Pour afficher et gérer des structures de données :

1. Cliquez sur **[!UICONTROL Structures de données]** dans le panneau de gauche.
1. (Facultatif) Pour créer une structure de données, cliquez sur **Créer une structure de données**.

   Pour obtenir des instructions sur la création d’une structure de données, consultez [Configurer la structure de données](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) dans l’article Créer et gérer des magasins de données.
1. (Facultatif) Pour localiser une structure de données dans la liste, saisissez son nom ou son identifiant dans le champ **[!UICONTROL Rechercher]**.
1. (Facultatif) Pour afficher uniquement les structures pour lesquelles le mode Strict est activé ou désactivé, filtrez la liste en cliquant sur la liste déroulante dans l&#39;en-tête de la colonne **Strict**, puis en sélectionnant le statut Strict que vous souhaitez filtrer.
1. (Facultatif) Pour afficher les champs d’une structure et le contenu imbriqué, cliquez sur **[!UICONTROL Afficher la structure]** pour cette structure.
1. (Facultatif) Pour afficher l’emplacement d’utilisation d’une structure, cliquez sur **[!UICONTROL Afficher les personnes à charge]** pour cette structure.

   Les magasins de données et les scénarios qui font référence à la structure sont répertoriés. Cliquez sur un magasin de données ou un scénario pour l’ouvrir.

1. (Facultatif) Pour modifier les champs d&#39;une structure ou un paramètre Strict, cliquez sur la coche en regard de cette structure de données, puis cliquez sur **Modifier** dans la barre située en bas de l&#39;écran.

   Si des magasins de données ou des scénarios existants peuvent être affectés par la modification, un avertissement s’affiche avant l’enregistrement.

1. (Facultatif) Pour supprimer une structure, cliquez sur la coche en regard de cette structure de données, puis cliquez sur **Supprimer** dans la barre située en bas de l’écran.

   * Vous ne pouvez pas supprimer une structure utilisée par un magasin de données.
   * Si les scénarios utilisent la structure , un avertissement s’affiche. Pour continuer, sélectionnez **[!UICONTROL Supprimer quand même]**.
   * Si Fusion ne peut pas vérifier si la structure est en cours d’utilisation, elle ne supprime pas la structure.

1. (Facultatif) Pour supprimer plusieurs structures à la fois, cliquez sur la coche en regard des structures de données à supprimer, puis cliquez sur **Supprimer** dans la barre située en bas de l’écran.

   Fusion ignore les structures qui ne peuvent pas être supprimées. Une fois l’opération terminée, un résumé répertorie les éléments qui ont été supprimés, ceux qui ont été ignorés et ceux qui ont échoué.

## Générateur de structure de données

Il n’est pas toujours nécessaire de créer des structures de données. Workfront Fusion peut générer des structures de données à partir de données existantes. Vous fournissez un échantillon de données, puis le générateur crée automatiquement une structure de données en fonction de cet échantillon. Vous pouvez ensuite modifier manuellement la structure de données créée si nécessaire.

Pour générer une structure de données, consultez [Configurer la structure de données](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) dans l’article Entrepôts de données.

![Générateur de structure de données](assets/data-structure-generator-350x341.jpg)
