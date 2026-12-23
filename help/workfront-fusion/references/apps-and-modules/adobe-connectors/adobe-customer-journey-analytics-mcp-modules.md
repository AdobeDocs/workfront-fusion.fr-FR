---
title: Modules MCP Adobe Customer Journey Analytics
description: Avec les modules MCP Adobe Customer Journey Analytics, vous pouvez interroger les données d’analyse à l’aide d’invites en langage naturel et utiliser les résultats dans vos scénarios Adobe Workfront Fusion.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 12%
---
# Modules MCP Adobe Customer Journey Analytics

Utilisez Adobe Customer Journey Analytics MCP dans Adobe Workfront Fusion pour interroger Customer Journey Analytics (CJA) à l’aide d’invites en langage naturel et utiliser les résultats dans vos scénarios. Vous pouvez découvrir les vues de données, mesures, dimensions et autres composants disponibles, exécuter des rapports et, éventuellement, créer ou mettre à jour des composants pris en charge par le biais d’outils que vous sélectionnez explicitement.

L’application se connecte à CJA à l’aide des informations d’identification de serveur à serveur OAuth d’Adobe IMS. Les données et opérations disponibles dépendent des autorisations CJA du compte technique et des outils que vous sélectionnez dans le module .

Un fournisseur d’IA traite l’invite et sélectionne parmi les outils que vous autorisez. Les informations d’identification CJA et celles du fournisseur d’IA sont distinctes.

Pour obtenir des instructions sur la création d’un scénario, consultez les articles sous [Créer des scénarios : index d’article](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Pour plus d’informations sur les modules, consultez les articles sous [Modules : index des articles](/help/workfront-fusion/references/modules/modules-toc.md).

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

* Accès à l’organisation et aux vues de données Customer Journey Analytics que vous souhaitez utiliser.
* Un projet Adobe Developer Console avec des informations d’identification de serveur à serveur OAuth et l’API Customer Journey Analytics.
* Compte technique affecté à un profil de produit d’API CJA approprié.
* **Accès en lecture seule MCP** pour découvrir les composants et exécuter des rapports, ou **Accès complet MCP** pour les opérations de création et de mise à jour prises en charge. Le compte technique a également besoin des autorisations CJA sous-jacentes pour chaque action que vous demandez.
* Un fournisseur d’IA, configuré via la clé LLM du module ou via la configuration Adobe Managed AI de votre administrateur Fusion.

Pour plus d’informations sur la configuration des profils de produit, voir [Autorisations MCP](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) dans la documentation MCP Adobe Analytics.

## Connexion d’Adobe Customer Journey Analytics MCP à Workfront Fusion {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

1. Dans le module **[!UICONTROL Traiter une invite utilisateur]**, cliquez sur **[!UICONTROL Ajouter]** en regard du champ **[!UICONTROL Connexion]**.
1. Remplissez les champs suivants :

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Saisissez un nom pour la nouvelle connexion.</td>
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
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Saisissez l’ID client à partir des informations d’identification de serveur à serveur de Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Saisissez le secret client à partir des informations d’identification de serveur à serveur Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS organization ID]</td>
      <td>Saisissez l’ID d’organisation IMS associé aux informations d’identification et à l’organisation CJA que vous souhaitez utiliser.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td><p>Saisissez la liste exacte des étendues qui s’affiche pour les informations d’identification de serveur à serveur dans le Adobe Developer Console. Copiez les portées à partir des informations d’identification. N’utilisez pas les portées d’une ancienne intégration utilisateur-OAuth.</p><p>Le compte technique a besoin d’un profil de produit API CJA avec un accès en lecture seule MCP, ou un accès complet MCP pour la création et la mise à jour, ainsi que des autorisations CJA sous-jacentes.</p></td>
     </tr>
    </tbody>
   </table>

1. Cliquez sur **[!UICONTROL Continuer]** pour créer la connexion et revenir au module.

Cette connexion n&#39;utilise pas de connexion au navigateur. Vous n’avez pas besoin de configurer un URI de redirection ni de fournir un jeton d’actualisation. Workfront Fusion obtient un jeton d’accès d’Adobe IMS à l’aide des informations d’identification et le renouvelle si nécessaire.

La création d’une connexion vérifie l’authentification et initialise la connexion au serveur MCP. Il n’exécute pas de rapport d’analyse et n’appelle pas de fournisseur d’IA. Une connexion réussie ne prouve pas qu’un outil ou une vue de données spécifique est autorisé pour le compte technique.

Ne placez jamais de secrets client, de jetons d’accès ou de clés de fournisseur d’IA dans les invites, le texte d’entrée du scénario ou les captures d’écran.

## Module Adobe Customer Journey Analytics MCP et ses champs

Lorsque vous configurez le module Adobe Customer Journey Analytics MCP, Workfront Fusion affiche les champs répertoriés ci-dessous. En plus de cela, des champs supplémentaires peuvent s’afficher, selon des facteurs tels que votre niveau d’accès dans l’application ou le service. Un titre en gras dans un module indique un champ obligatoire.

Si le bouton « Mapper » apparaît au-dessus d’un champ ou d’une fonction, vous pouvez l’utiliser pour définir des variables et des fonctions pour ce champ. Pour plus d’informations, consultez [Mappage d’informations d’un module à l’autre](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Bouton (bascule) de mappage](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Actuellement, il n’existe qu’un seul module dans le connecteur MCP Adobe Customer Journey Analytics. Les rapports et les opérations de composant sont des outils utilisés par ce module. Il ne s’agit pas de modules distincts.

### Traiter une invite utilisateur

Ce module envoie une invite en langage naturel à Customer Journey Analytics et renvoie la réponse. Un modèle d’IA utilise les outils que vous sélectionnez pour exécuter la requête.

Ce module n’est pas interactif. Cela ne fonctionne pas comme une session de conversation qui vous demande d’approuver une opération d’écriture avant son exécution. Si votre processus d’entreprise nécessite une approbation, intégrez l’approbation à votre scénario avant une étape qui peut écrire ou modifier vos données.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL CLÉ LLM] <i>(Facultatif, avancé)</i></td>
   <td>
    <p>Select la clé de votre fournisseur d’IA. Ne laissez ce champ vide que si votre administrateur Fusion a configuré l’IA gérée Adobe.</p>
    <ul>
     <li><p><b>OpenAI ou Anthropic</b> : Select une clé contenant le fournisseur et la clé API. Les paramètres du modèle et du jeton dépendent de la configuration de la clé.</p></li>
     <li><p><b>Amazon Bedrock</b> : Select une clé contenant la région, l’ID de la clé d’accès et la clé d’accès secrète.</p></li>
    </ul>
    <p>Les informations d’identification CJA ne s’authentifient pas auprès du fournisseur d’IA. Si aucun fournisseur n’est configuré, le module renvoie une erreur. Le traitement d’une invite peut entraîner des frais de la part de votre fournisseur d’IA.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>Pour obtenir des instructions sur la connexion de votre compte Customer Journey Analytics à Workfront Fusion, consultez <a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Connexion d’Adobe Customer Journey Analytics MCP à Workfront Fusion</a> dans cet article.</p><p>Lorsque vous sélectionnez une connexion, le module charge les champs d’outil.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Outils en lecture seule (indicateur de serveur)]</td>
   <td><p>Select outils en lecture seule que l’invite peut utiliser. Le nombre d’outils disponibles s’affiche dans le libellé du champ. Pour tous les sélectionner, sélectionnez **[!UICONTROL Select all]**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Outils d’écriture (indicateur de serveur)]</td>
   <td><p>Select outils que l’invite peut utiliser pour apporter des modifications, comme la création ou la mise à jour d’un composant. Select uniquement les outils nécessaires. Le nombre d’outils disponibles s’affiche dans le libellé du champ. Pour tous les sélectionner, sélectionnez **[!UICONTROL Select all]**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools with unknown permissions]</td>
   <td><p>Ce champ s’affiche uniquement lorsque certains outils ne disposent pas d’une annotation en lecture seule reconnue. Examinez ces outils avant de les activer.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Entrez votre invite]</td>
   <td><p>Saisissez ou mappez la question ou l’opération que l’IA doit effectuer. L’invite peut contenir jusqu’à 10 000 unités de chaîne JavaScript. Certains caractères, dont certains émoticônes, comptent pour deux.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Data view ID]</td>
   <td><p>Facultatif. Saisir ou mapper l’identifiant d’une vue de données. Le module indique au modèle d’IA d’utiliser cet identifiant dans les outils qui en ont besoin. Cela ne limite pas les données auxquelles la connexion peut accéder. L’accès est contrôlé par CJA.</p></td>
  </tr>
 </tbody>
</table>

#### Sélection d’outil

* Le modèle d’IA ne peut utiliser que les outils que vous sélectionnez. Si vous ne sélectionnez aucun outil, le modèle ne comporte aucun outil. Cela ne signifie pas que tous les outils sont autorisés.
* Le fait de mentionner un outil dans l’invite ne l’active pas.
* La liste d’outils provient du serveur connecté. Si un outil que vous avez sélectionné n’est plus disponible ou change de groupe, rouvrez le module et actualisez votre sélection.
* Les groupes reflètent les annotations du serveur. Ils ne garantissent pas qu&#39;un outil est inoffensif ou autorisé. Par exemple, un outil tel que `setDefaultSessionDataViewId` peut modifier l&#39;état persistant du serveur, même si le serveur le classe en lecture seule. Ne la sélectionnez pas pour les rapports ordinaires, sauf si vous souhaitez cette modification.
* Pour écrire, demandez explicitement l’opération dans l’invite, puis sélectionnez uniquement les outils nécessaires. Les autorisations CJA s’appliquent toujours. La liste des outils que vous sélectionnez est appliquée. Les instructions de l’invite ne sont pas une limite de sécurité équivalente.

#### Vues des données

Le champ **[!UICONTROL ID de la vue de données]** guide le modèle d’IA. Elle ne limite pas les outils pouvant accéder à la vue de données.

* Pour utiliser une vue de données, saisissez son identifiant dans le champ et identifiez la vue de données dans l’invite. Vérifiez le journal d&#39;audit pour vérifier l&#39;ID réellement utilisé.
* Pour utiliser plusieurs vues de données, identifiez-les dans l’invite et indiquez si vous souhaitez traiter chacune d’elles, uniquement les premières ou une vue spécifique. Laissez le champ **[!UICONTROL ID de la vue de données]** vide. Une liste d’identifiants seule n’indique pas de manière fiable au modèle de toutes les parcourir.
* N’ajoutez pas de totaux provenant de différentes vues de données, sauf si vous avez confirmé qu’ils sont comparables et ne se chevauchent pas.

#### Sortie

Le module renvoie ses résultats dans la collection **[!UICONTROL Data]** :

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>La réponse finale du modèle IA, en langage naturel. Il ne s’agit pas d’un schéma de rapport garanti.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Détails sur l’exécution, notamment l’invite, l’identifiant de session, la durée et les appels d’outil lorsque le runtime les signale.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>Les outils qui ont été appelés, avec leurs arguments, la sortie, s’ils ont réussi, la séquence et le timing. Les noms d’outils dans le journal d’audit peuvent inclure un préfixe de serveur. Par exemple, <code>cja__runReport</code> correspond à <code>runReport</code> dans le champ Outil.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>Récapitulatif des comptes, statut et temps de traitement.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Facultatif. Nombre de requêtes d’IA et de jetons signalés par le runtime. Il ne s’agit pas d’une mesure commerciale CJA ni d’un relevé de facturation. Les décomptes peuvent être manquants ou partiels.</td>
  </tr>
 </tbody>
</table>

Pour vérifier les résultats d’un rapport, examinez les appels d’outil et leur sortie dans le journal d’audit, et pas seulement la réponse finale. Une réponse peut réussir sans appeler d’outil CJA.

Un zéro renvoyé par l’API de création de rapports est un résultat valide pour cette vue de données, cette mesure, ces filtres et cette période. Cela ne signifie pas que votre organisation ne dispose d’aucune donnée d’analyse. Les lignes manquantes, les données indisponibles et les erreurs d’outil ne sont pas des zéros.

Traitez les résultats d’analyse et les journaux d’audit comme des données sensibles et appliquez vos contrôles normaux d’accès, de conservation et de partage.

## Exemples

Voici des exemples d’invites. Les résultats dépendent de vos autorisations et de vos données. Remplacez les espaces réservés par les valeurs que vous êtes autorisé à utiliser. Select les outils répertoriés pour chaque exemple dans les champs d’outil et ne sélectionnez pas les outils d’écriture ni les outils d’autorisation inconnue.

### Exemple : découverte de vues de données accessibles

Select l&#39;outil `findDataViews` et utilisez l&#39;invite suivante :

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### Exemple : découverte de mesures et de dimensions

Select les outils `findMetrics` et `findDimensions`, et utilisez l’invite suivante :

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### Exemple : exécution d&#39;un rapport quotidien

Select des outils `describeCja`, `findMetrics`, `findDimensions` et `runReport`, et utilisez l’invite suivante :

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

Utilisez des dates explicites et une période dont vous savez qu’elle contient des données.

## Dépannage

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">La connexion ne peut pas obtenir de jeton Adobe IMS</td>
   <td>Vérifiez l’ID client, le secret client, les portées et l’organisation. Copiez les portées à partir des informations d’identification dans le Adobe Developer Console. Ne collez pas les informations d’identification dans les threads d’assistance.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur d’autorisation ou d’autorisation se produit</td>
   <td>Vérifiez le profil de produit du compte technique, son accès au MCP et l’autorisation CJA sous-jacente pour l’action que vous avez demandée. Après avoir modifié les autorisations, reconnectez-vous comme indiqué dans le guide des autorisations Adobe MCP.</td>
  </tr>
  <tr>
   <td role="rowheader">Les champs d’outil ne se chargent pas ou un outil sélectionné n’est plus disponible</td>
   <td>Vérifiez la connexion, rouvrez le module et actualisez votre sélection d’outils.</td>
  </tr>
  <tr>
   <td role="rowheader">Le module renvoie une erreur indiquant que l’IA gérée par Adobe nécessite une URL de passerelle et une clé API</td>
   <td>Demandez à votre administrateur Fusion de configurer l’IA gérée par Adobe ou sélectionnez une clé LLM prise en charge dans le module . Il ne s’agit pas d’informations d’identification CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">La réponse est conviviale, mais n’a aucun résultat CJA</td>
   <td>Vérifier le journal d’audit. Select uniquement les outils dont votre requête a besoin. Une salutation n’a pas besoin de CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">Un rapport réussit, mais affiche des zéros</td>
   <td>Comparez les mêmes vues de données, mesures, filtres et dates dans CJA Workspace. Ne supposez pas que toutes vos données sont vides.</td>
  </tr>
  <tr>
   <td role="rowheader">Une seule vue de données est interrogée, bien que vous en ayez répertorié plusieurs</td>
   <td>Indiquez à l’invite de parcourir chaque vue de données et de limiter la portée. Vérifiez les <code>dataViewId</code> de chaque appel d’outil dans le journal d’audit.</td>
  </tr>
  <tr>
   <td role="rowheader">Le jeton expire pendant l’exécution de l’invite</td>
   <td>Vérifiez le journal d’audit et validez la connexion avant de réessayer. Le module ne relit pas automatiquement l’invite après une erreur 401, et les appels précédents peuvent déjà avoir des données écrites.</td>
  </tr>
 </tbody>
</table>

## Limites

* Le module lit une page de la liste d’outils à partir du serveur. Si le catalogue du serveur comporte plusieurs pages, les outils des pages ultérieures risquent de ne pas s’afficher.
* L’exécution de l’outil dépend du fournisseur et du modèle d’IA, des schémas d’outil, de vos autorisations et de vos données. Le nombre d’appels à l’outil, la durée et le coût du jeton varient.
* Les workflows d’écriture s’exécutent automatiquement. Workfront Fusion ne fournit pas d’étape d’approbation générale ni de restauration.

