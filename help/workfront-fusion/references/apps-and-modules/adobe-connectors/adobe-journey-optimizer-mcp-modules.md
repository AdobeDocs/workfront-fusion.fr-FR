---
title: Modules MCP Adobe Journey Optimizer
description: Le module Adobe Journey Optimizer MCP envoie une invite en langage naturel à Adobe Journey Optimizer, à l’aide d’un modèle d’IA et des outils que vous sélectionnez.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 8%
---
# Modules MCP Adobe Journey Optimizer

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

Dans un scénario Adobe Workfront Fusion, vous pouvez utiliser le module MCP de Adobe Journey Optimizer pour envoyer une invite en langage naturel à Adobe Journey Optimizer. Un modèle d’IA exécute la requête à l’aide des seuls outils Adobe Journey Optimizer que vous sélectionnez explicitement. Vous pouvez ensuite mapper la réponse et les détails de l’exécution aux étapes suivantes de votre scénario.

Le connecteur fournit un module, **Traiter une invite utilisateur**. Il ne fournit pas de module distinct pour chaque opération Adobe Journey Optimizer. Les opérations disponibles dépendent des outils proposés par le service connecté, des outils que vous sélectionnez et des autorisations du compte technique dans votre connexion.

Pour plus d’informations sur la connexion aux serveurs MCP pour d’autres applications, consultez [Ajouter une invite d’IA à votre scénario](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md).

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

Pour utiliser le module Adobe Journey Optimizer MCP, vous avez besoin des éléments suivants :

* Informations d’identification de serveur à serveur OAuth de Adobe Journey Optimizer à partir de Adobe Developer Console. Un administrateur qui peut fournir en toute sécurité l’identifiant client, le secret client et les portées des informations d’identification doit approuver les informations d’identification.
* Un compte technique pour ces informations d’identification avec le profil de produit, le rôle, le sandbox et l’accès aux opérations de Adobe Journey Optimizer dont les outils que vous prévoyez d’utiliser ont besoin. <!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* Nom exact du sandbox dans lequel un outil que vous sélectionnez en nécessite un.
* Une configuration de fournisseur d’IA distincte. Votre administrateur Fusion configure l’IA gérée par Adobe ou vous sélectionnez une clé LLM pour un fournisseur d’IA. Pour plus d’informations, voir [Fournisseur d’IA](#ai-provider).
* Approbation de votre entreprise pour envoyer l’invite, les informations d’outil et les résultats au fournisseur d’IA que vous utilisez et pour exécuter les opérations que les outils que vous sélectionnez effectuent.

Pour plus d’informations sur la création d’informations d’identification, voir :

* [Premier appel API Adobe Journey Optimizer](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Référence d’authentification Adobe Journey Optimizer](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Connexion de Adobe Journey Optimizer MCP à Workfront Fusion {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

Vous pouvez créer une connexion à Adobe Journey Optimizer directement depuis le module MCP de Adobe Journey Optimizer.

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
      <td>Saisissez l’ID client des informations d’identification de serveur à serveur OAuth de Adobe Journey Optimizer dans le Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Saisissez le secret client des informations d’identification de serveur à serveur OAuth Adobe Journey Optimizer dans Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Saisissez les portées exactes que le Adobe Developer Console répertorie pour les informations d’identification de serveur à serveur OAuth de Adobe Journey Optimizer. Conservez les virgules ou les espaces qui les séparent. N’entrez pas les portées que vous avez créées, les portées d’un autre produit tel que Customer Journey Analytics, ni les portées OAuth des utilisateurs telles que <code>openid</code> et <code>AdobeID</code>.</td>
     </tr>
    </tbody>
   </table>

1. Cliquez sur **[!UICONTROL Continuer]** pour créer la connexion et revenir au module.

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

Cette connexion n&#39;utilise pas de connexion au navigateur. Vous ne saisissez pas de jeton d’accès ou d’actualisation, d’URI de redirection, d’ID d’organisation, d’adresse de serveur personnalisée ou de sandbox dans la connexion. Workfront Fusion utilise les informations d’identification pour obtenir un jeton d’accès d’Adobe IMS et le renouvelle si nécessaire.

Lorsque vous créez la connexion, Workfront Fusion vérifie qu’elle peut obtenir un jeton et qu’elle peut démarrer une session avec le service MCP Adobe Journey Optimizer. Il n’exécute pas d’outil Adobe Journey Optimizer et n’appelle pas de fournisseur d’IA. Une connexion réussie ne prouve pas que le compte technique a l’autorisation d’utiliser un outil ou un sandbox spécifique.

>[!IMPORTANT]
>
>Ne placez jamais de secrets client, de jetons d’accès ou de clés de fournisseur d’IA dans les invites, le champ Nom du sandbox, le texte d’entrée du scénario ou les captures d’écran.

Seule la connexion serveur à serveur est proposée dans le champ **[!UICONTROL Connexion]** du module. L’utilisateur OAuth n’est pas proposé.

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Module Adobe Journey Optimizer MCP et ses champs

Lorsque vous configurez le module Adobe Journey Optimizer MCP, Workfront Fusion affiche les champs répertoriés ci-dessous. En plus de cela, des champs supplémentaires peuvent s’afficher, selon des facteurs tels que votre niveau d’accès dans l’application ou le service. Un titre en gras dans un module indique un champ obligatoire.

Si le bouton « Mapper » apparaît au-dessus d’un champ ou d’une fonction, vous pouvez l’utiliser pour définir des variables et des fonctions pour ce champ. Pour plus d’informations, consultez [Mappage d’informations d’un module à l’autre](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Bouton (bascule) de mappage](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Actuellement, il n’existe qu’un seul module dans le connecteur MCP Adobe Journey Optimizer. Les opérations proposées par Adobe Journey Optimizer sont des outils utilisés par ce module. Il ne s’agit pas de modules distincts.

### Traiter une invite utilisateur

Ce module envoie une invite en langage naturel à Adobe Journey Optimizer et renvoie la réponse. Un modèle d’IA utilise les outils que vous sélectionnez pour exécuter la requête.

Ce module n’est pas interactif. Cela ne fonctionne pas comme une conversation qui vous demande d’approuver une action avant son exécution. Si votre processus d’entreprise requiert une approbation, intégrez l’approbation dans votre scénario avant le module d’invite de l’utilisateur Traiter un .

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>Pour obtenir des instructions sur la connexion de votre compte Adobe Journey Optimizer à Workfront Fusion, consultez <a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Connexion de Adobe Journey Optimizer MCP à Workfront Fusion</a> dans cet article.</p><p>Lorsque vous sélectionnez une connexion, le module charge les champs d’outil.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Sandbox name]</td>
   <td><p>Facultatif. Saisissez ou mappez le nom exact du sandbox Adobe Journey Optimizer dans lequel vous souhaitez que l’invite fonctionne. Il s’agit d’un champ de texte et non d’une liste. Pour plus d’informations, voir <a href="#sandbox-name" class="MCXref xref">Nom du sandbox</a> dans cet article.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Outils en lecture seule (indicateur de serveur)]</td>
   <td><p>Select les outils que le service Adobe Journey Optimizer MCP étiquette comme étant en lecture seule et que l’invite peut utiliser. Le nombre d’outils disponibles s’affiche dans le libellé du champ. Pour tous les sélectionner, sélectionnez <b>[!UICONTROL Select all]</b>. Select uniquement les outils dont l’invite a besoin. Le libellé en lecture seule du service est une indication, et non une garantie qu’un outil ne peut pas modifier les données.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Outils d’écriture (indicateur de serveur)]</td>
   <td><p>Select outils que l’invite peut utiliser pour apporter des modifications, comme la création ou la mise à jour d’un élément. Le nombre d’outils disponibles s’affiche dans le libellé du champ. Select est un outil d’écriture uniquement lorsque l’action souhaitée l’exige et que votre processus d’entreprise l’autorise.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools with unknown permissions]</td>
   <td><p>Ce champ s’affiche uniquement lorsque le service Adobe Journey Optimizer MCP propose des outils qu’il n’a pas étiquetés comme outils de lecture seule ou d’écriture. Examinez chaque outil individuellement avant de le sélectionner. Ne supposez pas que ces outils sont en lecture seule.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Entrez votre invite]</td>
   <td><p>Saisissez ou mappez la tâche que l’IA doit effectuer. L’invite ne peut pas être vide. Elle peut atteindre 10 000 unités de chaîne JavaScript, comptabilisées avant que les espaces au début et à la fin ne soient supprimés. Certains caractères, dont certains émoticônes, comptent comme deux unités. Indiquez la tâche exacte, le contexte nécessaire à la tâche et l’action prévue.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL CLÉ LLM] <i>(Facultatif, avancé)</i></td>
   <td>
    <p>Select la clé de votre fournisseur d’IA. Si vous laissez ce champ vide, le module utilise l’IA gérée par Adobe, que votre administrateur Fusion doit avoir configurée. Pour plus d’informations, consultez <a href="#ai-provider" class="MCXref xref">Fournisseur d’IA</a> dans cet article.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### Sélection d’outil {#tool-selection}

* Le modèle d’IA ne peut utiliser que les outils que vous sélectionnez. Si vous ne sélectionnez aucun outil, le modèle ne comporte aucun outil. Cela ne signifie pas que tous les outils sont autorisés.
* Le fait de mentionner un outil dans l’invite ne l’active pas.
* Le module lit la liste des outils du service connecté lorsque vous sélectionnez la connexion. Les outils qui s’affichent peuvent changer. Si un outil que vous avez sélectionné n’est plus disponible ou passe à un autre groupe, rouvrez le module et sélectionnez à nouveau les outils.
* Les groupes en lecture seule, en écriture et inconnus reflètent les libellés du service. Il ne s&#39;agit pas d&#39;une décision d&#39;autorisation. Un outil du groupe en lecture seule ne s’est pas avéré inoffensif.
* L’invite peut demander une action, telle que créer, mettre à jour, publier, activer, exécuter ou supprimer quelque chose, uniquement si vous avez sélectionné un outil capable de le faire. Le module ne demande pas de confirmation avant l’action. Un outil autorisé peut s’exécuter pendant le scénario sans autre étape d’approbation.
* Ne sélectionnez pas tous les outils. Select le plus petit ensemble dont l’invite a besoin.
* Même si vous ne sélectionnez aucun outil, le module valide toujours la connexion et appelle le fournisseur d’IA. Il ne s’agit pas d’un test gratuit de votre connexion, et un fournisseur d’IA peut facturer ce test.

### Nom du sandbox {#sandbox-name}

Le champ **[!UICONTROL Nom du sandbox]** donne à l’invite un seul sandbox dans lequel travailler.

| Situation | Fonctionnement du module |
| --- | --- |
| Vous saisissez un nom de sandbox | Workfront Fusion envoie le nom du sandbox avec chaque requête au service MCP de Adobe Journey Optimizer et indique au modèle d’IA d’utiliser ce nom pour les arguments de sandbox des outils qui en ont besoin. |
| Vous laissez le champ vide | Workfront Fusion n’envoie aucun nom de sandbox. Le modèle d’IA utilise les noms exacts des sandbox que votre invite fournit lorsqu’un outil en a besoin. |
| Un outil nécessite un sandbox, mais aucun n’est fourni ou le nom n’est pas clair | Le modèle d’IA n’appelle pas cet outil et la réponse demande le nom exact du sandbox. Le module n&#39;attend pas de réponse. Ajoutez le nom du sandbox au champ ou à l’invite, puis réexécutez le scénario. |
| Le champ et l’invite nomment différents sandbox | Le modèle d’IA est invité à conserver le nom du sandbox à partir du champ . Évitez les conflits de ce type. |

Gardez à l’esprit les points suivants :

* Saisissez le nom exact du sandbox, et non son titre ou son identifiant. Le nom peut comporter jusqu’à 256 caractères avant que les espaces au début et à la fin ne soient supprimés. Il ne peut contenir que des caractères ASCII imprimables. Les onglets, sauts de ligne et autres caractères de contrôle ne sont pas autorisés.
* Ne saisissez pas plusieurs noms de sandbox dans le champ. Pour utiliser plusieurs sandbox, laissez le champ vide et attribuez un nom à chaque sandbox dans l’invite, si l’outil que vous avez sélectionné le prend en charge.
* Après avoir modifié le nom du sandbox, vérifiez vos sélections d’outils.
* La saisie d’un nom de sandbox ne donne pas au compte technique l’autorisation d’utiliser ce sandbox et ne garantit pas que le modèle d’IA utilise correctement le nom dans chaque appel d’outil. Vérifiez les arguments que l’outil appelle utilisés dans les détails de la réponse.
* Les noms de sandbox que vous avez saisis dans les anciennes versions de la connexion ou du module sont ignorés.

### Fournisseur d’IA {#ai-provider}

Le fournisseur d’IA que le module utilise est distinct de vos informations d’identification Adobe Journey Optimizer. Votre ID client, votre secret client et vos portées ne s’authentifient pas auprès du fournisseur d’IA et une clé LLM ne donne aucune autorisation au compte technique. Si le fournisseur d’IA n’est pas configuré, le module renvoie une erreur. Le traitement d’une invite peut entraîner des frais de la part de votre fournisseur d’IA.

* **IA gérée par Adobe :** Le module utilise ce fournisseur si vous laissez le champ **[!UICONTROL Clé LLM]** vide. Votre administrateur ou administratrice Fusion le configure. Si l’administrateur n’a pas configuré l’IA gérée par Adobe, une clé LLM vierge ne fonctionne pas.
* **OpenAI ou Anthropic :** Select une clé LLM contenant le fournisseur et sa clé API.
* **Amazon Bedrock :** Select une clé LLM contenant la région, l’ID de la clé d’accès et la clé d’accès secrète.

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### Sortie de module

Le module renvoie ses résultats dans la collection **[!UICONTROL Data]** :

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>Texte de la réponse du modèle d’IA. Une réponse textuelle ne prouve pas que l’opération qu’elle décrit a réussi.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Enregistrement de l’exécution : ID de session, invite d’origine, heure de début, heure de fin, durée totale, statut, réponse finale, appels à l’outil et nombre total d’appels à l’outil réussis et en échec.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>Une entrée pour chaque appel à l’outil : ID, nom de l’outil, nom du client, arguments, heure de début, heure de fin, durée, si l’appel a réussi, son ordre dans la séquence et sa sortie. Utilisez ces entrées pour vérifier quel outil s’est exécuté et quels arguments il a utilisés.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>L’exécution s’est condensée en appels d’outil totaux, appels réussis, appels ayant échoué, temps de traitement et statut.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Facultatif. Utilisation du modèle d’IA observée par Workfront Fusion : statut, nombre de requêtes de modèle, requêtes avec des informations d’utilisation, jetons d’entrée, jetons de sortie, jetons totaux et jetons d’entrée de lecture et d’écriture dans le cache. Il ne s’agit pas d’une facture et elle n’inclut pas l’utilisation par Adobe Journey Optimizer. Les valeurs manquantes signifient que l’utilisation n’a pas été signalée. Une valeur égale à zéro est une valeur signalée.</td>
  </tr>
 </tbody>
</table>

Si l’exécution échoue, le module peut renvoyer une erreur au lieu de la sortie ci-dessus. Vérifiez les sorties de chaque outil, les messages d’erreur et le statut avant de vous fier à la réponse.

Les invites, les valeurs mappées, les arguments d’outil et les résultats peuvent inclure des informations sensibles. N’incluez pas d’enregistrements ou d’informations d’identification client réels dans les invites ou les exemples.

## Exemples

Les invites suivantes ne sont que des exemples. Remplacez chaque espace réservé par une valeur réelle que vous êtes autorisé à utiliser. Avant d’utiliser un exemple, ouvrez le module et vérifiez le nom réel et les arguments de chaque outil que vous sélectionnez. Ne vous fiez pas à l’exemple pour choisir un outil.

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### Récupérer un nombre limité d’éléments

1. Select le nom du sandbox dans le champ **[!UICONTROL Nom du sandbox]**. Par exemple, saisissez `<EXACT_SANDBOX_NAME>`.
1. Select : un seul outil, un outil Adobe Journey Optimizer révisé qui répertorie les parcours.
1. Dans le champ **[!UICONTROL Entrez votre invite]**, saisissez :

   > Utilisez uniquement l’outil de liste sélectionné pour récupérer au plus cinq enregistrements de parcours et résumer les identifiants et les champs qu’il renvoie réellement. Ne créez, ne mettez pas à jour, ne publiez, n’activez, n’exécutez ou ne supprimez rien. Si l’outil ne peut pas le faire ou si l’entrée requise est manquante, ne l’appelez pas et expliquez la limitation. Signaler les erreurs d&#39;accès au lieu d&#39;inventer des enregistrements.

La limite de cinq enregistrements et l’instruction de ne rien modifier sont des instructions pour le modèle d’IA. Elles ne sont pas appliquées par Workfront Fusion. Ce que l’outil peut faire dépend de l’outil et des autorisations du compte technique.

### Indiquez le sandbox dans l’invite

Ne renseignez pas le champ **[!UICONTROL Nom du sandbox]** et indiquez le nom du sandbox dans l’invite :

> Dans la sandbox `<EXACT_SANDBOX_NAME>`, utilisez uniquement l’outil de liste sélectionné pour récupérer au plus cinq enregistrements de parcours et résumer les identifiants et les champs qu’il renvoie réellement. Ne modifiez rien.

Sans nom de sandbox dans le champ, Workfront Fusion n’envoie aucun nom de sandbox. Certains outils peuvent nécessiter davantage de contexte de requête. Cette approche ne fonctionne donc pas pour tous les outils.

### Expliquer le texte sans utiliser les données Adobe Journey Optimizer

Select n’a pas d’outils et saisissez :

> Expliquez cette note de planification du parcours en trois points : `<NON-SENSITIVE_TEXT>`. Utilisez uniquement le texte fourni ici. Ne récupérez et ne modifiez aucune donnée Adobe Journey Optimizer.

Le module utilise toujours votre fournisseur d’IA, ce qui peut entraîner des frais. Cet exemple n’affiche pas l’accès à Adobe Journey Optimizer.

## Dépannage

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Le module ou la connexion serveur à serveur n'est pas disponible</td>
   <td>Le connecteur n’est peut-être pas encore disponible dans votre environnement. Contactez votre administrateur Fusion. Ouvrez à nouveau le module et sélectionnez à nouveau la connexion pour recharger les champs.</td>
  </tr>
  <tr>
   <td role="rowheader">La connexion ne peut pas être créée car la demande de jeton échoue</td>
   <td>Demandez à votre administrateur de vérifier l’ID client, le secret client et les portées exactes que le Adobe Developer Console répertorie pour les informations d’identification Adobe Journey Optimizer.</td>
  </tr>
  <tr>
   <td role="rowheader">La requête de jeton fonctionne, mais la vérification de la connexion échoue</td>
   <td>Un jeton seul ne suffit pas. Vérifiez auprès de votre administrateur l’accès réseau au service Adobe Journey Optimizer MCP et les autorisations Adobe Journey Optimizer du compte technique.</td>
  </tr>
  <tr>
   <td role="rowheader">Les champs d’outil ne se chargent pas</td>
   <td>Les champs d’outil se chargent uniquement une fois la connexion validée et le module a trouvé les outils disponibles. Vérifiez la connexion et le message d’erreur qui s’affiche.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur indique que le nom du sandbox n’est pas valide</td>
   <td>Saisissez le nom exact du sandbox, et non son titre ou son identifiant. Utilisez uniquement des caractères ASCII imprimables, sans tabulations ni sauts de ligne et ne dépassant pas 256 caractères. Saisissez un seul nom et mappez une valeur qui est du texte.</td>
  </tr>
  <tr>
   <td role="rowheader">La réponse demande un sandbox ou une autre entrée manquante</td>
   <td>Ajoutez le nom exact du sandbox ou toute autre entrée manquante au champ ou à l’invite, puis réexécutez le scénario. Le module ne peut pas attendre de réponse pendant une exécution.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur indique qu’un outil sélectionné n’est plus disponible</td>
   <td>Rouvrez le module, vérifiez la liste actuelle des outils, puis sélectionnez à nouveau l’outil de votre choix. Le module ne sélectionne pas d’autre outil pour vous.</td>
  </tr>
  <tr>
   <td role="rowheader">Le service renvoie un HTTP 401 ou 403</td>
   <td>Vérifiez l’autorisation du compte technique et le contexte de la requête avec votre administrateur Adobe Journey Optimizer. Ces erreurs seules n’indiquent pas quel rôle est manquant, si le sandbox existe ou si une portée ou un nom de sandbox différent résoudrait le problème.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur indique que la configuration de l’IA est manquante</td>
   <td>Configurez une clé LLM pour votre fournisseur d’IA ou demandez à votre administrateur Fusion de configurer l’IA gérée par Adobe. Vos informations d’identification Adobe Journey Optimizer ne sont pas celles du fournisseur d’IA.</td>
  </tr>
  <tr>
   <td role="rowheader">La sortie ne comporte aucun appel d’outil</td>
   <td>Vérifiez que vous avez sélectionné les outils. Si vous n’en avez sélectionné aucun, le modèle ne comporte aucun outil. Le modèle peut également avoir décidé de ne pas appeler d’outil, par exemple en raison de l’absence du contexte requis. Une réponse sans appels d’outils ne contient pas de données Adobe Journey Optimizer actives.</td>
  </tr>
  <tr>
   <td role="rowheader">L’exécution signale un échec de traitement</td>
   <td>Vérifiez le statut et les sorties de l’outil avant de réexécuter le scénario. Le module ne réessaye pas tout seul et une opération peut avoir déjà été exécutée avant l’erreur. N’exécutez pas à nouveau un scénario sans vérifier si les outils que vous avez sélectionnés peuvent modifier les données.</td>
  </tr>
 </tbody>
</table>

## Limites

* Le module lit une seule page de la liste d’outils à partir du service connecté. Si le service divise sa liste d’outils en plusieurs pages, certains outils peuvent ne pas apparaître.
* Les résultats sont générés par un modèle d’IA. Le module ne garantit pas que le modèle utilise correctement les outils ou les arguments, ou qu’il reste dans les limites que vous décrivez dans une invite.
* Le module ne garantit pas le comportement en lecture seule, n’applique pas les arguments sandbox de chaque appel d’outil ou ne contourne pas les autorisations.
