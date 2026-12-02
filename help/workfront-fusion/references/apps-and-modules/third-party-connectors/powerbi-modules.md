---
title: Modules Power BI
description: Adobe Workfront Fusion nécessite une licence Adobe Workfront Fusion en plus d’une licence Adobe Workfront.
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 77%
---
# Modules [!DNL Power BI]

[!DNL Power BI] est une application qui vous permet de visualiser et de présenter des données à vos parties prenantes. Elle peut utiliser des données provenant de diverses sources.

>[!NOTE]
>
>Workfront Fusion n’est pas une source de données. Workfront Fusion peut créer et utiliser des sources de données, mais elle ne stocke pas vos données.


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
   <td role="rowheader">Licence Adobe Workfront Fusion</td> 
   <td>
   <p>Basé sur les opérations : disponible pour les organisations disposant de licences basées sur les opérations</p>
   <p>Basé sur un connecteur (hérité) : Workfront Fusion pour l’automatisation et l’intégration du travail </p>
   </td> 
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

Pour plus d’informations sur les licences Adobe Workfront Fusion, consultez [Licences Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Informations sur l’API Microsoft Power BI

Le connecteur Power BI Microsoft utilise les éléments suivants :

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">URL de base</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Version de l’API</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Balise API</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## Connecter [!DNL Power BI] à Workfront Fusion {#connect-power-bi-to-workfront-fusion}

* [Connexion de Power BI à Workfront Fusion à l’aide d’un compte personnel](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [Connexion de Power BI à Workfront Fusion à l’aide d’un principal de service](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### Connexion de Power BI à Workfront Fusion à l’aide d’un compte personnel

Pour obtenir des instructions sur la connexion de votre compte [!DNL Power BI] à Workfront Fusion avec un compte personnel, consultez [Création d’une connexion à Adobe Workfront Fusion - Instructions de base](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md).

### Connexion de Power BI à Workfront Fusion à l’aide d’un principal de service

Vous pouvez créer une connexion qui utilise un principal de service (une connexion API d’application) au lieu d’un compte personnel. Cela s’avère utile lorsque vous souhaitez que la connexion s’exécute en tant qu’identité d’application ou de service plutôt qu’en tant que personne spécifique. Cela peut s’avérer utile pour que l’intégration ne se rompe pas si, par exemple, cette personne quitte l’entreprise ou modifie son mot de passe.

+++ Développez pour afficher les instructions de connexion de Power BI à Adobe Workfront Fusion à l’aide d’un principal de service.

>[!IMPORTANT]
>
>Ce type de connexion est disponible pour tous les modules [!DNL Power BI], à l’exception des modules de la catégorie [Applications](#apps). Les modules d’applications ne prennent pas en charge l’authentification du principal de service. Pour les utiliser, créez une connexion avec un compte personnel.

* [Conditions préalables à la connexion de Power BI à Workfront Fusion à l’aide d’un principal de service](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [Création de l’enregistrement de l’application dans l’ID Microsoft Entra](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [Créer un secret client](#create-a-client-secret-service-principal)
* [Collecter les détails de votre connexion](#collect-your-connection-details-service-principal)
* [Accorder l’accès principal de service à Power BI](#give-the-service-principal-access-to-power-bi)
* [Créer la connexion](#create-the-connection-service-principal)

#### Conditions préalables à la connexion de Power BI à Workfront Fusion à l’aide d’un principal de service

Pour créer cette connexion, vous avez besoin des éléments suivants :

* **Accès de l’administrateur global** ou de l’administrateur de l’application **dans l’ID d’entrée Microsoft, pour enregistrer l’application.** Si vous ne disposez pas de cet accès, demandez à un membre de votre équipe informatique ou d’identité de terminer cette étape pour vous.
* Un accès administrateur à Power BI, afin de donner au principal du service l’accès à votre contenu Power BI. Il s’agit souvent d’une personne différente de celle qui gère l’identifiant Microsoft Entra.

#### Créer l’enregistrement de l’application dans l’ID Microsoft Entra (principal de service) {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. Connectez-vous au centre d’administration [!DNL Microsoft Entra].
1. Accédez à **[!UICONTROL Enregistrements des applications]** > **[!UICONTROL Nouvel enregistrement]**.
1. Donnez à l’application un nom clair et reconnaissable. Par exemple, `Workfront Fusion Power BI Integration`.
1. Laissez **[!UICONTROL URI de redirection]** vide. Cette connexion n’implique aucune connexion via un navigateur.
1. Select **[!UICONTROL Inscription]**.
1. Continuer vers [Créer un secret client](#create-a-client-secret-service-principal).

#### Créer un secret client {#create-a-client-secret-service-principal}

1. Dans votre enregistrement de nouvelle application, accédez à **[!UICONTROL Certificats et secrets]**.
1. Select **[!UICONTROL Nouveau secret client]**, ajoutez une description et choisissez une période d’expiration.
1. Sélectionnez **[!UICONTROL Ajouter]**.
1. Copiez immédiatement la **[!UICONTROL valeur]** du secret. Il s’affiche une seule fois. Si vous quittez cette page avant de la copier, vous devez en créer une nouvelle.
1. Continuer vers [Collecter les détails de votre connexion](#collect-your-connection-details-service-principal).

#### Collecter les détails de votre connexion (principal de service) {#collect-your-connection-details-service-principal}

1. Sur la page **[!UICONTROL Aperçu]** de l’enregistrement de l’application, notez les valeurs suivantes. Vous les saisissez lors de la création de la connexion dans le module .

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Tenant ID]</td>
      <td>Sur la page Aperçu, intitulé <b>ID de répertoire (client)</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Sur la page Aperçu, intitulé <b>ID d’application (client)</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Valeur copiée dans <a href="#create-a-client-secret-service-principal" class="MCXref xref">Créer un secret client</a>.</td>
     </tr>
    </tbody>
   </table>

1. Continuer vers [Accorder l&#39;accès principal au service à Power BI](#give-the-service-principal-access-to-power-bi).

#### Accorder l’accès principal de service à Power BI

L’enregistrement de l’application dans Microsoft Entra ID crée uniquement son identité. L&#39;application n&#39;a pas encore accès à vos données [!DNL Power BI]. Vous accordez cet accès dans [!DNL Power BI].

Pour plus d’informations, consultez la documentation de Power BI.

#### Créer la connexion {#create-the-connection-service-principal}

1. Dans un module [!DNL Power BI], cliquez sur **[!UICONTROL Ajouter]** en regard du champ [!UICONTROL Connexion] pour ouvrir la zone **[!UICONTROL Créer une connexion]**.
1. Dans le champ [!UICONTROL Type de connexion], sélectionnez **[!UICONTROL Microsoft Power BI (API de l’application)]**.
1. Remplissez les champs suivants :

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Saisissez un nom pour la connexion que vous créez.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Tenant ID]</td>
      <td>Saisissez l’ID <b>de répertoire (client)</b> à partir de la page Aperçu de l’enregistrement de l’application.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Saisissez l’<b>ID d’application (client)</b> à partir de la page Aperçu de l’enregistrement de l’application.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Saisissez la valeur de secret client que vous avez copiée dans <a href="#create-a-client-secret-service-principal" class="MCXref xref">Créer un secret client</a>.</td>
     </tr>
    </tbody>
   </table>

1. Cliquez sur **[!UICONTROL Continuer]** pour enregistrer la connexion et revenir au module.

   Si tout est correctement configuré, la connexion est validée avec succès.

+++

## Modules [!DNL Power BI] et leurs champs

Lorsque vous configurez [!DNL Power BI], Workfront Fusion affiche les champs répertoriés ci-dessous. En plus de cela, des champs supplémentaires peuvent s’afficher, selon des facteurs tels que votre niveau d’accès dans l’application ou le service. Un titre en gras dans un module indique un champ obligatoire.

Si le bouton « Mapper » apparaît au-dessus d’un champ ou d’une fonction, vous pouvez l’utiliser pour définir des variables et des fonctions pour ce champ. Pour plus d’informations, voir [Mapper des informations d’un module à l’autre dans Adobe Workfront Fusion](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Bouton (bascule) de mappage](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Tableaux de bord](#dashboards)
* [Rapports](#reports)
* [Jeu de données](#dataset)
* [Applications](#apps)
* [Autre](#other)

### Tableaux de bord

* [Créer un tableau de bord](#create-a-dashboard)
* [Obtenir un tableau de bord](#get-a-dashboard)
* [Obtenir une mosaïque de tableau de bord](#get-a-dashboard-tile)
* [Mosaïques de tableau de bord de liste](#list-dashboard-tiles)
* [Liste des tableaux de bord](#list-dashboards)

#### [!UICONTROL Créer un tableau de bord]

Ce module d’action crée un nouveau tableau de bord.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>Saisissez ou mappez un nom pour le tableau de bord.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe qui sera propriétaire du nouveau tableau de bord.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Obtenir un tableau de bord]

Ce module d’action permet de récupérer les métadonnées d’un tableau de bord spécifié.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
      <td>
        <p>Sélectionnez ou mappez l’option pour choisir le tableau de bord pour lequel vous souhaitez récupérer des métadonnées.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du tableau de bord pour lequel vous souhaitez récupérer des métadonnées.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire des tableaux de bord dont vous souhaitez récupérer les métadonnées.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Obtenir une tuile de tableau de bord]

Ce module d’action récupère les métadonnées d’une tuile de tableau de bord spécifiée.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
      <td>
        <p>Sélectionnez ou affichez l’option pour choisir les détails du tableau de bord que vous souhaitez récupérer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du tableau de bord dont vous souhaitez récupérer les détails.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tile ID]</td>
      <td>Saisissez ou mappez l’identifiant de la tuile [!DNL Power BI] dont vous souhaitez récupérer les détails.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire de la tuile que vous souhaitez récupérer.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Répertorier des tuiles du tableau de bord]

Ce module de recherche permet de récupérer une liste de tuiles de tableau de bord.

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
    <td>
      <p>Sélectionnez ou affichez l’option pour choisir le tableau de bord dont vous voulez répertorier les tuiles.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Dashboard ID]</td>
    <td>
      <p>Saisissez ou mappez l’identifiant du tableau de bord qui contient les tuiles que vous souhaitez répertorier.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Group ID]  </td>
    <td>Sélectionnez ou mappez l’identifiant du groupe qui possède les tableaux de bord contenant les tuiles que vous souhaitez répertorier.</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Limit]  </td>
    <td>
      <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL Répertorier des tableaux de bord]

Ce module de recherche permet de récupérer une liste de tableaux de bord.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>
        <p>Sélectionnez ou mappez l’identifiant du groupe propriétaire des tableaux de bord que vous souhaitez répertorier.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>

### Rapports

* [Copie d’un rapport](#copy-a-report)
* [Suppression d’un rapport](#delete-a-report)
* [Obtenir un rapport](#get-a-report)
* [Rapports de liste](#list-reports)

#### [!UICONTROL Copier un rapport]

Ce module d’action copie un rapport existant.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Sélectionnez ou affichez l’option pour choisir le rapport que vous souhaitez copier.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du rapport que vous souhaitez copier.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire du rapport que vous souhaitez copier.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL New Copied Report Name]</td>
      <td>Saisissez ou mappez un nom pour le nouveau rapport.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Supprimer un rapport]

Ce module d’action supprime un rapport.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Sélectionnez ou affichez l’option pour choisir le rapport que vous souhaitez supprimer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du rapport que vous souhaitez supprimer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire du rapport que vous souhaitez supprimer.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Obtenir un rapport]

Ce module d’action permet de récupérer les métadonnées d’un rapport spécifié.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Sélectionnez ou mappez l’option pour choisir le rapport pour lequel vous souhaitez récupérer des métadonnées.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du rapport pour lequel vous souhaitez récupérer des métadonnées.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire du rapport dont vous souhaitez récupérer les métadonnées.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Répertorier des rapports]

Ce module de recherche permet de récupérer une liste de rapports.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>
        <p>Sélectionnez ou mappez l’identifiant du groupe propriétaire des rapports que vous souhaitez répertorier.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>


### Jeu de données

* [Ajouter/supprimer des lignes dans une table de jeu de données](#add-or-delete-rows-in-a-dataset-table)
* [Créer un jeu de données](#create-a-dataset)
* [Suppression d’un jeu de données](#delete-a-dataset)
* [Obtenir un jeu de données](#get-a-dataset)
* [Liste des jeux de données](#list-datasets)
* [Actualiser un jeu de données](#refresh-a-dataset)

#### [!UICONTROL Ajouter ou supprimer des lignes dans un tableau de jeu de données]

Ce module d’action ajoute ou supprime des lignes d’un tableau de jeu de données push spécifié.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a table]</td>
      <td>Select ou mappez l’option pour sélectionner le jeu de données contenant le tableau à ajuster.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dataset ID]</td>
      <td>Saisissez ou mappez l’identifiant du jeu de données qui contient les lignes que vous souhaitez ajouter ou supprimer.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Table Name]  </td>
      <td>
        <p>Saisissez ou mappez le nom du tableau qui contient les lignes que vous souhaitez ajouter ou supprimer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Saisissez ou mappez l’identifiant du groupe propriétaire du jeu de données.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select the Action]</td>
      <td>
        <p>Sélectionnez ou mappez l’action que vous souhaitez effectuer.</p>
        <ul>
          <li>
            <p>[!UICONTROL Add rows]</p>
          </li>
          <li>
            <p>[!UICONTROL Delete All Rows]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>
        <p>Ajoutez les champs de la ligne.</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Key]</b>
            </p>
            <p>Saisissez ou mappez le nom de la clé.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Field Type]</b>
            </p>
            <p>Sélectionnez ou mappez le type de champ :</p>
            <ul>
              <li>
                <p>Booléen</p>
              </li>
              <li>
                <p>Date</p>
              </li>
              <li>
                <p>Texte</p>
              </li>
              <li>
                <p>Nombre</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL Value]</p>
            <p>Saisissez ou mappez la valeur de la clé.</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Créér un jeu de données]

Ce module d’action crée un nouveau jeu de données.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>Saisissez ou mappez un nom pour le jeu de données.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe qui sera propriétaire du nouveau jeu de données.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Default Mode]</td>
      <td>
        <p>Sélectionnez ou mappez le mode par défaut pour le jeu de données :</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b> : jeu de données avec une connexion en direct à [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As on Prem]</b> : jeu de données avec une connexion en direct au service [!DNL On-premise Analysis].</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>: jeu de données qui permet un accès programmatique pour l’introduction de données dans le système de gestion des données. [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>: jeu de données qui prend en charge la diffusion de données en continu et permet un accès programmatique pour l’introduction de données dans le système. [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>: jeu de données qui prend en charge la diffusion de données en continu.</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tables]</td>
      <td>Ajoutez des tableaux au jeu de données. Pour les champs, voir <a href="#Table" class="MCXref_0">Champs de tableau</a>.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>Ajoutez les sources de données. Pour les champs, voir <a href="#Data" class="MCXref_0">Champs des sources de données</a>.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>Sélectionnez ou mappez la politique intentionnelle pour le jeu de données :</p>
        <ul>
          <li>
            <p>[!UICONTROL None]</p>
          </li>
          <li>
            <p>[!UICONTROL Basic FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### Champs du tableau

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>
        <p>  Saisissez ou mappez un nom pour le tableau.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Columns]</td>
      <td>
        <p>Ajoutez les colonnes :</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Name]</b>
            </p>
            <p>Saisissez (mappez) un nom de colonne.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Data Type]</b>
            </p>
            <p>Sélectionnez ou mappez le type de données :</p>
            <ul>
              <li>
                <p>[!UICONTROL String]</p>
              </li>
              <li>
                <p>[!UICONTROL Integer]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolean]</p>
              </li>
              <li>
                <p>[!UICONTROL Date Time]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL Format String]</b>
            </p>
            <p>Saisissez (mappez) la chaîne de format.</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>Saisissez ou mappez les détails des lignes.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Measures]</td>
      <td>Ajoutez la mesure pour les tableaux.</td>
    </tr>
  </tbody>
</table>

##### Champs des sources de données

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Database]  </td>
      <td>
        <p>Saisissez ou mappez la base de données que vous souhaitez utiliser.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>Saisissez ou mappez le nom du serveur que vous souhaitez utiliser.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>Saisissez ou mappez l’URL que vous souhaitez utiliser.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Data source ID]</td>
      <td>
        <p>  Saisissez ou mappez l’identifiant de la source de données.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Data source Type]  </td>
      <td>
        <p>Sélectionnez ou mappez le type de source de données. Exemple : SQL.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gateway ID]  </td>
      <td>Saisissez ou mappez l’identifiant de la passerelle que vous souhaitez utiliser.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Supprimer un jeu de données]

Ce module d’action supprime un jeu de données.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Sélectionnez ou affichez l’option pour choisir le jeu de données que vous souhaitez supprimer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du jeu de données que vous souhaitez supprimer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire du jeu de données que vous souhaitez supprimer.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Obtenir un jeu de données]

Ce module d’action permet de récupérer les métadonnées d’un jeu de données spécifié.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Sélectionnez ou mappez l’option pour choisir le rapport pour lequel vous souhaitez récupérer des métadonnées.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Saisissez ou mappez l’identifiant du jeu de données pour lequel vous souhaitez récupérer des métadonnées.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire du jeu de données pour lequel vous souhaitez récupérer des métadonnées.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Répertorier des jeux de données]

Ce module de recherche permet de récupérer une liste de jeux de données.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Sélectionnez ou mappez l’identifiant du groupe propriétaire du rapport dont vous souhaitez récupérer les métadonnées.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]</td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Actualiser un jeu de données]

Ce module d’action actualise un jeu de données spécifié.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a dataset]</td>
      <td>Sélectionnez ou mappez l’option pour sélectionner le jeu de données que vous souhaitez actualiser.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dataset ID]</td>
      <td>Saisissez ou mappez l’identifiant du jeu de données que vous souhaitez actualiser.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Table Name]  </td>
      <td>
        <p>Saisissez ou mappez le nom du tableau qui contient les lignes que vous souhaitez ajouter ou supprimer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Saisissez ou mappez l’identifiant du groupe propriétaire du jeu de données.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Notify Option]  </td>
      <td>
        <p>Sélectionnez ou mappez l’option à notifier :</p>
        <ul>
          <li>
            <p>[!UICONTROL Mail on Completion]</p>
          </li>
          <li>
            <p>[!UICONTROL Mail on Failure]</p>
          </li>
          <li>
            <p>[!UICONTROL No Notification]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Applications

>[!NOTE]
>
>Les modules d’applications ne prennent pas en charge le type de connexion du principal de service. Pour plus d’informations, voir [Connexion de Power BI à Workfront Fusion à l’aide d’un principal de service](#connect-power-bi-to-workfront-fusion-using-a-service-principal).

* [Obtenir une application](#get-an-app)
* [Obtenir le tableau de bord d’une application](#get-an-apps-dashboard)
* [Obtenir un rapport d’application](#get-an-apps-report)
* [Liste des tableaux de bord de l’application](#list-apps-dashboards)
* [Liste des rapports de l’application](#list-apps-reports)
* [Liste des applications](#list-apps)
* [Applications Watch](#watch-apps)

#### [!UICONTROL Obtenir une application]

Ce module d’action permet de récupérer les métadonnées d’une application spécifiée.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>Sélectionnez ou mappez l’identifiant de l’application que vous souhaitez récupérer.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Obtenir le tableau de bord d’une application]

Ce module d’action récupère les métadonnées du tableau de bord d’une application spécifiée.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>Sélectionnez ou mappez l’ID de l’application qui contient le tableau de bord que vous souhaitez récupérer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>  Sélectionnez ou mappez l’ID du tableau de bord que vous souhaitez récupérer.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Obtenir le rapport d’une application]

Ce module d’action permet de récupérer les métadonnées du rapport d’une application donnée.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>Sélectionnez ou mappez l’identifiant de l’application qui contient le rapport que vous souhaitez récupérer.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>  Sélectionnez ou mappez l’identifiant du rapport que vous souhaitez récupérer.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Répertorier les applications]

Ce module de recherche permet de récupérer une liste de toutes les applications installées.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Répertorier les tableaux de bord d’une application]

Ce module de recherche permet de récupérer une liste de tableaux de bord à partir d’une application donnée.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]</td>
      <td>Sélectionnez ou mappez l’identifiant de l’application à partir de laquelle vous souhaitez répertorier les tableaux de bord.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Répertorier les rapports d’une application]

Ce module de recherche permet de récupérer une liste de tous les rapports de l’application spécifiée.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]</td>
      <td>Sélectionnez ou mappez l’identifiant de l’application à partir de laquelle vous souhaitez répertorier les rapports.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Surveiller des applications]

Ce module déclencheur lance un scénario lorsqu’une application est mise à jour.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Saisissez ou mappez le nombre maximum d’enregistrements que le module doit renvoyer pour chaque cycle d’exécution du scénario.</p>
      </td>
    </tr>
  </tbody>
</table>

### Autre

#### [!UICONTROL Effectuer un appel API]

Ce module d’action effectue un appel API à l’API [!DNL Power BI].

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la procédure de connexion de votre compte [!DNL Power BI] à Workfront Fusion, voir <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Créer une connexion vers Adobe Workfront Fusion - Instructions de base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Path]</p>
      </td>
      <td>
        <p>Saisissez un chemin relatif à <code>https://api.powerbi.com</code>. Exemple : <code>/v1.0/myorg/datasets</code>.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Method]</p>
      </td>
      <td>
        <p>Sélectionnez la méthode de requête [!UICONTROL HTTP] dont vous avez besoin pour configurer l’appel API. Pour plus d’informations, consultez les méthodes de requête [!UICONTROL HTTP].</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Headers]</td>
      <td>
        <p>Ajoutez les en-têtes de la requête sous la forme d’un objet JSON standard.</p>
        <p>Par exemple, <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion ajoute automatiquement des en-têtes d’autorisation et des en-têtes x-api-key.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Query String]  </td>
      <td>
        <p>Saisissez la chaîne de requête.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Body]</td>
   <td> <p>Ajoutez le contenu du corps de l’appel API sous la forme d’un objet JSON standard.</p> <p>Note :  <p>Lorsque vous utilisez des instructions conditionnelles telles que <code>if</code> dans votre JSON, placez les guillemets à l’extérieur de l’instruction conditionnelle.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
