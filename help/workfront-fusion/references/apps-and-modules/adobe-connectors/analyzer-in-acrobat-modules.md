---
title: Analyseur dans les modules Acrobat
description: Dans un scénario Adobe Workfront Fusion, vous pouvez charger des documents vers Analyzer dans Acrobat, rechercher des documents traités et récupérer les informations structurées extraites.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 33%
---
# Modules [!DNL Analyzer in Acrobat]

Dans un scénario Adobe Workfront Fusion, vous pouvez charger des documents vers [!DNL Analyzer in Acrobat], rechercher des documents traités et récupérer les informations structurées extraites de ces documents.

[!DNL Analyzer in Acrobat] traite les documents (PDF, DOC et DOCX) et en extrait des informations structurées et vérifiables. Vous pouvez utiliser les valeurs extraites pour automatiser les workflows. Par exemple, vous pouvez remplir un formulaire à partir d’un contrat joint à une demande.

Pour obtenir des instructions sur la création d’un scénario, consultez les articles sous [Créer des scénarios : index d’article](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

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
   <p>Si votre organisation dispose d’un package Workfront Select ou Prime qui n’inclut pas l’automatisation et l’intégration de Workfront, elle doit acquérir Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Pour plus d’informations sur le contenu de ce tableau, consultez [Conditions d’accès requises dans la documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Pour plus d’informations sur les licences Adobe Workfront Fusion, consultez [Licences Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Conditions préalables

Pour utiliser les modules [!DNL Analyzer in Acrobat], vous devez disposer d&#39;un compte technique dans le Adobe Developer Console. Un compte technique utilise l’authentification de serveur à serveur OAuth, de sorte que la connexion ne dépend pas de la connexion d’un utilisateur individuel.

Pour créer un compte technique, vous devez disposer d’un accès de développeur ou être l’administrateur système de votre organisation.

Pour obtenir des instructions sur la création d’un compte technique, consultez [Aperçu de l’API REST Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer) dans la documentation du développeur Adobe Acrobat Sign.

Pour charger des documents, la connexion doit agir au nom d’un utilisateur. Cet utilisateur doit appartenir au même compte que le compte technique et doit être inscrit pour ce compte. Pour plus d’informations sur l’accès d’un utilisateur, voir « Activer l’accès X-On-Name » dans la [Présentation de l’API REST Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer).

## Connecter [!DNL Analyzer in Acrobat] à Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

Pour créer une connexion à [!DNL Analyzer in Acrobat], vous avez besoin de l’ID client, du secret client et des portées des informations d’identification OAuth de serveur à serveur dans votre projet Adobe Developer Console. Pour plus d&#39;informations, voir [Conditions préalables](#prerequisites).

1. Dans n’importe quel module [!DNL Analyzer in Acrobat], cliquez sur **[!UICONTROL Ajouter]** en regard du champ **[!UICONTROL Connexion]**.
1. Remplissez les champs suivants :

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Saisissez un nom pour la connexion.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Environment]</td>
      <td>Indiquez si vous vous connectez à un environnement de production ou hors production.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>Indiquez si vous vous connectez à un compte de service ou à un compte personnel.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Adobe IMS environment] (Avancé)</td>
      <td>Select l’environnement Adobe IMS qui émet le jeton d’accès pour vos informations d’identification. La valeur par défaut est <b>[!UICONTROL Production]</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL On-name user]</td>
      <td>
       <p>Saisissez l’utilisateur pour lequel cette connexion agit, au format <code>email:{email}</code> ou <code>userid:{userGuid}</code>.</p>
       <p>Ce champ est requis pour charger des documents. Elle est facultative pour d’autres opérations. L’utilisateur doit appartenir au même compte que votre compte technique et doit être placé sur la liste autorisée. Si vous laissez ce champ vide, l’appelant est retiré du jeton d’accès.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Saisissez l’ID client à partir de vos informations d’identification Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Saisissez le secret client à partir de vos informations d’identification Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Saisissez les portées séparées par des virgules à partir de vos informations d’identification Adobe Developer Console. La valeur par défaut est de <code>openid,AdobeID,additional_info.projectedProductContext</code>.</td>
     </tr>
    </tbody>
   </table>

1. Cliquez sur **[!UICONTROL Continuer]** pour créer la connexion et revenir au module.

## Modules [!DNL Analyzer in Acrobat] et leurs champs

Lorsque vous configurez les modules [!DNL Analyzer in Acrobat], Workfront Fusion affiche les champs répertoriés ci-dessous. En plus de ces derniers, des champs [!DNL Analyzer in Acrobat] supplémentaires peuvent s’afficher, selon des facteurs tels que votre niveau d’accès dans l’application ou le service. Un titre en gras dans un module indique un champ obligatoire.

Si le bouton « Mapper » apparaît au-dessus d’un champ ou d’une fonction, vous pouvez l’utiliser pour définir des variables et des fonctions pour ce champ. Pour plus d’informations, consultez [Mappage d’informations d’un module à l’autre](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Bouton (bascule) de mappage](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documents](#documents)
* [Attributs](#attributes)
* [Autre](#other)

### Documents

* [Rechercher des documents](#find-documents)
* [Obtenir les valeurs extraites](#get-extracted-values)
* [charger un document ;](#upload-a-document)

#### [!UICONTROL Rechercher des documents]

Ce module recherche les documents ou récupère leur statut de traitement.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la connexion de votre compte [!DNL Analyzer in Acrobat] à Workfront Fusion, consultez <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connexion d’Analyzer dans Acrobat à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expression de filtre]</td>
   <td>Saisissez ou mappez une expression de filtre, sous la forme d’un objet [!DNL Analyzer in Acrobat] <code>FilterExpression</code>. L’objet prend en charge les éléments imbriqués <code>andExpressions</code> ou <code>filter</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Limit]</td>
   <td>Saisissez ou mappez le nombre maximal de documents que le module doit renvoyer au cours de chaque cycle d’exécution du scénario. La valeur par défaut est de <code>10</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document IDs]</td>
   <td>Pour chaque document à rechercher, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez l'ID du document.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Saisissez ou mappez l’identifiant de la collection contenant les documents que vous souhaitez rechercher.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connector ID]</td>
   <td>Saisissez ou mappez l’identifiant du connecteur d’où proviennent les documents.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Attribute IDs]</td>
   <td>Pour chaque attribut en fonction duquel vous souhaitez filtrer les documents, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez l'identifiant de l'attribut.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Statuses]</td>
   <td>Pour chaque statut de traitement en fonction duquel vous souhaitez filtrer les documents, cliquez sur <b>Ajouter un élément</b> et sélectionnez le statut.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Obtenir les valeurs extraites]

Ce module récupère les détails du document et les valeurs d’attribut extraites.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la connexion de votre compte [!DNL Analyzer in Acrobat] à Workfront Fusion, consultez <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connexion d’Analyzer dans Acrobat à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document ID]</td>
   <td>Saisissez ou mappez l’ID du document pour lequel vous souhaitez récupérer les détails et les valeurs extraites.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Saisissez ou mappez l’identifiant de la collection contenant le document.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Charger un document]

Ce module charge un document vers [!DNL Analyzer in Acrobat] pour traitement.

>[!NOTE]
>
>Pour charger des documents, le champ **[!UICONTROL Utilisateur pour le compte de]** de votre connexion est obligatoire.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la connexion de votre compte [!DNL Analyzer in Acrobat] à Workfront Fusion, consultez <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connexion d’Analyzer dans Acrobat à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Source file]</td>
   <td>Sélectionnez un fichier source à partir d’un module précédent ou mappez le nom et les données du fichier source.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection IDs]</td>
   <td>Pour chaque collection à laquelle vous souhaitez ajouter le document, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez l'identifiant de la collection.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Attributs

* [Rechercher les attributs pertinents](#find-relevant-attributes)

#### [!UICONTROL Rechercher les attributs pertinents]

Ce module récupère les groupes d’attributs disponibles pour la recherche.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la connexion de votre compte [!DNL Analyzer in Acrobat] à Workfront Fusion, consultez <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connexion d’Analyzer dans Acrobat à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Includes]</td>
   <td>Pour chaque source d’attributs que vous souhaitez inclure dans la réponse, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez la source. Si vous n’en ajoutez pas, le module est défini par défaut sur <code>user</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>Pour chaque champ supplémentaire que vous souhaitez inclure dans la réponse, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez le champ. Si vous n’en ajoutez pas, la réponse n’est pas développée.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Exclude]</td>
   <td>Pour chaque état d’attribut que vous souhaitez exclure de la réponse, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez l’état. Si vous n’en ajoutez pas, aucun attribut n’est exclu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Saisissez ou mappez l’identifiant (UUID) d’une collection pour filtrer les attributs.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Autre

* [Effectuer un appel API personnalisé](#make-a-custom-api-call)

#### [!UICONTROL Effectuer un appel API personnalisé]

Ce module effectue un appel API personnalisé à l’API [!DNL Analyzer in Acrobat] de votre organisation.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Pour obtenir des instructions sur la connexion de votre compte [!DNL Analyzer in Acrobat] à Workfront Fusion, consultez <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connexion d’Analyzer dans Acrobat à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>Saisissez un chemin d’accès relatif à votre URL de base [!DNL Analyzer in Acrobat].</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Method]</p> </td> 
   <td> <p>Sélectionnez la méthode de requête HTTP dont vous avez besoin pour configurer l’appel API. Pour plus d’informations, consultez <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Méthodes de requête HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Headers]</td> 
   <td> <p>Ajoutez les en-têtes de la requête sous la forme d’un objet JSON standard.</p> <p>Par exemple, <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion ajoute automatiquement des en-têtes d’autorisation.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Query String]</td> 
   <td> <p>Saisissez la chaîne de requête. Pour chaque paire clé/valeur, cliquez sur <b>Ajouter un élément</b> et saisissez la clé et la valeur.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Body]</td> 
   <td> <p>Ajoutez le contenu du corps de l’appel API sous la forme d’un objet JSON standard.</p> <p>Note :  <p>Lorsque vous utilisez des instructions conditionnelles telles que <code>if</code> dans votre JSON, placez les guillemets à l’extérieur de l’instruction conditionnelle.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

