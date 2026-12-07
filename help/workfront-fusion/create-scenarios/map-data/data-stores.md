---
title: Magasins de données dans Adobe Workfront Fusion
description: Un entrepôt de données, comparable à une base de données ou à un simple tableau, peut conserver des informations de scénarios, facilitant ainsi le transfert de données entre divers scénarios ou exécutions de scénarios. Vous pouvez utiliser un magasin de données pour stocker de nouvelles données provenant de différents systèmes lors de la synchronisation.
author: Becky
feature: Workfront Fusion
exl-id: 8bfa3201-45db-49d7-985d-9c324acd56b6
TQID: 'https://experienceleague.adobe.com/pCDU9BMkWEcUJZ9r4XN0dxEA8L89rWJyGQSWk10TiDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '1394'
ht-degree: 74%
---
# Créer et gérer des magasins de données

Un entrepôt de données, comparable à une base de données ou à un simple tableau, peut conserver des informations de scénarios, facilitant ainsi le transfert de données entre divers scénarios ou exécutions de scénarios. Vous pouvez utiliser un magasin de données pour stocker de nouvelles données provenant de différents systèmes lors de la synchronisation.

Les modules d’entrepôt de données vous permettent d’effectuer les actions suivantes sur les enregistrements de votre entrepôt de données Adobe Workfront Fusion :

* Ajouter
* Remplacer
* Mettre à jour
* Récupérer
* Supprimer
* Recherche
* Nombre

Pour plus d’informations sur l’utilisation des modules de l’entrepôt de données, consultez les [[!UICONTROL modules Entrepôt de données]](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md).

Pour une vidéo de présentation des entrepôts de données dans Workfront Fusion, voir :

* [Magasins de données](https://video.tv.adobe.com/v/3427029/){target=_blank}

Pour un exemple d’utilisation d’un magasin de données pour traiter les enregistrements dans un ordre équitable, consultez [File d’attente équitable dans un magasin de données](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#fair-queue-in-a-data-store) dans l’article Accélérer les scénarios.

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

## Espace de données disponible

Si votre entreprise utilise le nouveau modèle de formules Workfront (packages Select, Prime et Ultimate), la formule de votre entreprise affecte la taille et le nombre d’entrepôts de données disponibles pour votre instance Fusion.

### Formule Ultimate

Les instances de fusion avec le package Ultimate reçoivent ce qui suit :

* 100 Mo d’espace
* 50 entrepôts de données

### Formules Select et Prime

Les instances Fusion sur les packages Select ou Prime reçoivent :—>

* 100 Mo pour les 500 000 premières opérations.

* 10 Mo pour chaque tranche de 100 000 opérations supplémentaires.

  Par exemple, une organisation avec 600 000 opérations reçoit 110 Mo.

Chaque équipe de votre entreprise peut avoir jusqu’à 50 entrepôts de données. La taille combinée de ces entrepôts de données ne peut pas dépasser la taille totale des entrepôts de données de votre organisation.

## Création d’un magasin de données dans Workfront Fusion

* [Configurer l’entrepôt de données](#set-up-the-data-store)
* [Configurer la structure de données](#set-up-the-data-structure)

### Configurer l’entrepôt de données

Avant de pouvoir utiliser un magasin de données dans un module, vous devez le créer dans Workfront Fusion.

>[!NOTE]
>
>Votre entreprise dispose d’un nombre limité d’entrepôts de données disponibles. Si vous tentez de créer plus de magasins de données que vous n’en avez disponibles, Workfront renvoie une erreur [!UICONTROL Le nombre maximum de magasins est atteint].
>
>Pour plus d’informations, consultez dans cet article la section [Erreur Maximum d’entrepôts atteint](#maximum-stores-reached-error).

1. Connectez-vous à votre compte Workfront Fusion.
1. Cliquez sur **[!UICONTROL Entrepôts de données]** dans le panneau de navigation de gauche.
1. Cliquez sur **[!UICONTROL Ajouter un entrepôt de données]** dans le coin supérieur droit de l’écran.
1. Saisissez les paramètres du nouvel entrepôt de données.

   Un titre en gras sur un champ d’un module Workfront Fusion indique un paramètre obligatoire.

   <table style="table-layout:auto">
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td>[!UICONTROL Data store name] </td> 
      <td> <p>Saisissez un nom pour l’entrepôt de données. </p> </td> 
     </tr> 
     <tr> 
      <td> <p>[!UICONTROL Data Structure]</p> </td> 
      <td> <p>Une structure de données est une liste des colonnes d’un tableau. Cette liste indique le nom de la colonne et le type de données.</p> <p>Utilisez l’une des méthodes suivantes :</p> 
       <ul> 
        <li><b>Sélectionner une structure de données déjà créée</b></li> 
        <li><b>Ajouter une nouvelle structure de données</b> <p>Cliquez sur <strong>[!UICONTROL Add]</strong> pour créer une structure de données.</p> <p>Pour plus d’informations, consultez dans cet article la section <a href="#set-up-the-data-structure" class="MCXref xref">Configurer la structure de données</a>.</p> </li> 
        <li style="font-weight: bold;"> <p>Laisser le champ vide</p> <p style="font-weight: normal;">Si vous ne sélectionnez pas ou n’ajoutez pas de structure de données, la base de données ne contiendra que la clé primaire. Ce type de base de données est utile si vous souhaitez enregistrer uniquement des clés et si vous ne voulez savoir que si une clé spécifique existe ou non dans la base de données.</p> </li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td>Taille de stockage des données en Mo</td> 
      <td> <p>Allouez la taille de l’entrepôt de données en fonction de la taille totale de votre entrepôt de données interne.</p> <p> La valeur par défaut est de 10 Mo. Si vous disposez de moins de 10 Mo d’espace de stockage de données non alloué à partir de votre allocation de 95 Mo, la taille par défaut correspond à la quantité de stockage non alloué.  <p>Note : le montant réservé peut être modifié à tout moment.</p>  </td> 
     </tr> 
    </tbody> 
   </table>

### Configurer la structure de données

1. Lors de la création ou de la modification d’un magasin de données, cliquez sur **[!UICONTROL Ajouter]** en regard du champ Structure de données .
1. Dans la zone **[!UICONTROL Ajouter une structure de données]** qui s’affiche, configurez les champs suivants :

   <table style="table-layout:auto">
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td>[!UICONTROL Data structure name]</td> 
      <td> <p> Saisissez un nom pour la nouvelle structure de données.</p> </td> 
     </tr> 
     <tr> 
      <td> <p>[!UICONTROL Specification]</p> </td> 
      <td> <p>Pour configurer les colonnes de votre entrepôt de données, effectuez l’une des opérations suivantes :</p> 
       <ul> 
        <li> <p>Cliquez sur <strong>[!UICONTROL Add item]</strong> pour spécifier manuellement les propriétés d’une colonne.</p> <p>Saisissez le <strong>[!UICONTROL Name]</strong> et le <strong>[!UICONTROL Type]</strong> pour la colonne de l’entrepôt de données et définissez les propriétés correspondantes.</p> </li> 
        <li> <p>Cliquez sur <strong>[!UICONTROL Generator]</strong> pour déterminer les colonnes depuis les données d’exemple que vous fournissez.</p> 
         <div class="example" data-mc-autonum="<b>Example: </b>">
          <span class="autonumber"><span><b>Exemple :</b></span></span> 
          <p>Par exemple, les données d’exemple JSON suivantes créent trois colonnes : nom, âge et numéro de téléphone. Le numéro de téléphone est un ensemble de numéros de téléphone mobile et fixe.</p> 
          <p><code>&lbrace;</code> </p> 
          <p><code>"name":"John",</code> </p> 
          <p><code>"age":30,</code> </p> 
          <p><code>"phone number": &lbrace;</code> </p> 
          <p><code>"mobile":"987654321",</code> </p> 
          <p><code>"landline":"123456789"</code> </p> 
          <p><code>&rbrace;</code> </p> 
          <p><code>&rbrace;</code> </p> 
          <p>Colonnes vides dans la vue d’entrepôt de données :</p> 
          <p> <img src="assets/empty-columns-350x132.png" style="width: 350;height: 132;"> </p> 
          <p>Vous pouvez ajouter des valeurs à l’entrepôt de données manuellement ou à l’aide des modules d’entrepôt de données Workfront Fusion.</p> 
         </div> </li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td>[!UICONTROL Strict] </td> 
      <td> <p>Activez cette option pour vous assurer que le payload correspond aux structures de données. Les payloads qui contiennent des éléments supplémentaires non spécifiés dans la structure de données sont rejetées.</p> </td> 
     </tr> 
    </tbody> 
   </table>

## Modifier un magasin de données existant

Vous pouvez modifier les propriétés et le contenu d’un magasin de données existant dans la zone [!UICONTROL Magasins de données] de Workfront Fusion.

* [Modifier les propriétés d’un magasin de données](#edit-the-properties-of-a-data-store)
* [Modifier le contenu d’un magasin de données](#edit-the-contents-of-a-data-store)

### Modifier les propriétés d’un magasin de données

Les propriétés d’un magasin de données incluent la structure de données utilisée par le magasin de données, ainsi que la taille du magasin de données.

1. Cliquez sur **[!UICONTROL Icône de magasin de données]** ![dans le panneau de navigation de gauche pour ouvrir la zone [!UICONTROL Magasins de données].](assets/data-store-icon.png)
1. Cochez la case en regard du magasin de données à modifier, puis cliquez sur **Modifier** dans la bannière située en bas de l’écran.
1. (Facultatif) Si vous souhaitez remplacer la structure de données utilisée par ce magasin de données par une autre structure de données existante, sélectionnez-la dans le menu déroulant **[!UICONTROL Structure des données]**.

   Ou

   (Facultatif) Si vous souhaitez modifier la structure de données utilisée par ce magasin de données en une structure de données entièrement nouvelle, consultez dans cet article la section [Configurer la structure des données](#set-up-the-data-structure).

1. (Facultatif) Modifiez la taille du magasin de données en saisissant la nouvelle taille dans le champ **[!UICONTROL Taille de stockage des données en Mo]**.
1. Cliquer sur **[!UICONTROL Enregistrer]**.

### Modifier le contenu d’un magasin de données

1. Cliquez sur l’icône **[!UICONTROL Entrepôt de données]** ![icône d’entrepôt de données](assets/data-store-icon.png) dans le panneau de navigation de gauche pour ouvrir la zone [!UICONTROL Entrepôt de données].
1. Cochez la case en regard du magasin de données à modifier, puis cliquez sur **Parcourir** dans la bannière située en bas de l’écran.
1. (Facultatif) Ajoutez un nouvel élément au magasin de données en cliquant sur **[!UICONTROL Ajouter]**, puis saisissez les informations du nouvel élément.
1. (Facultatif) Supprimez un ou plusieurs éléments du magasin de données en cochant la case correspondant à cet élément, puis en cliquant sur **Supprimer la sélection** ou **Supprimer tout** dans le coin supérieur droit de l’écran.
1. Cliquer sur **[!UICONTROL Enregistrer]**.

## Dépannage

* [Restaurer des données perdues à partir d’un magasin de données](#restoring-lost-data-from-a-data-store)
* [Erreur d’espace insuffisant](#out-of-space-error)
* [Erreur de nombre maximum de magasins atteint](#maximum-stores-reached-error)

### Restaurer des données perdues à partir d’un magasin de données

Il n’existe actuellement aucun outil capable d’automatiser la restauration des données perdues.

#### Solution de contournement

1. Examinez tous les journaux d’exécution des scénarios dans lesquels des éléments ont été insérés dans le magasin de données.

   Pour plus d&#39;informations sur l&#39;examen des journaux d&#39;exécution, voir [Afficher l&#39;historique d&#39;exécution d&#39;un scénario](/help/workfront-fusion/manage-scenarios/view-scenario-execution-history.md).

1. Copiez les données.
1. Insérez à nouveau les données dans votre magasin de données.

   Pour plus d’informations sur l’insertion de données dans un magasin de données, consultez dans cet article la section [Modifier le contenu d’un magasin de données](#edit-the-contents-of-a-data-store).

### Erreur [!UICONTROL Espace insuffisant]

Une erreur [!UICONTROL Espace insuffisant] s’affiche, car les magasins de données que vous avez créés précédemment ont déjà été attribués à votre stockage de données alloué.

#### Solution de contournement

1. Modifiez l’un de vos magasins de données existants pour utiliser moins d’espace. De l’espace est ainsi libéré pour votre nouveau magasin de données.

   Pour plus d’informations, consultez dans cet article la section [Modifier les propriétés d’un magasin de données](#edit-the-properties-of-a-data-store) .

>[!NOTE]
>
>Nous vous recommandons de ne pas affecter tout votre espace à un seul magasin de données, sauf si vous avez la certitude que vous n’aurez pas besoin d’autres magasins de données.

### Erreur [!UICONTROL Nombre maximum de magasins atteint]

Une erreur [!UICONTROL Nombre maximal de magasins atteint] se produit, car votre organisation a utilisé tous ses magasins de données disponibles.

#### Solution de contournement

Pour réduire le nombre de magasins de données existants, envisagez d’effectuer l’une des opérations suivantes :

* Combiner des magasins de données existants
* Supprimer des magasins de données inutilisés
