---
title: Modules de l’agent du pilote GitHub
description: Dans un scénario Adobe Workfront Fusion, vous pouvez envoyer une invite de texte au copilote GitHub et utiliser sa réponse dans votre scénario, ainsi que la connecter à plusieurs applications et services tiers.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 11%
---
# Modules [!DNL GitHub Copilot Agent]

Utilisez [!DNL GitHub Copilot Agent] dans Adobe Workfront Fusion pour envoyer une invite de texte à [!DNL GitHub Copilot] et utiliser sa réponse dans votre scénario. L’application se connecte par l’intermédiaire de votre compte [!DNL GitHub]. Les modèles et l’accès disponibles dépendent de l’éligibilité [!DNL Copilot] et des politiques [!DNL GitHub] de ce compte.

Pour obtenir des instructions sur la création d’un scénario, consultez les articles sous [Créer des scénarios : index d’article](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Pour plus d’informations sur les modules, consultez les articles sous [Modules : index des articles](/help/workfront-fusion/references/modules/modules-toc.md).

>[!NOTE]
>
>Le connecteur [!DNL GitHub Copilot Agent] est actuellement en version bêta.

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

* Vous devez avoir accès à Workfront Fusion et l’autorisation de configurer le scénario et la connexion que vous souhaitez utiliser.
* Le compte [!DNL GitHub] utilisé par la connexion doit avoir un accès [!DNL GitHub Copilot] éligible.
* Pour utiliser le mode d’exécution **Démarrer sur GitHub**, le compte [!DNL GitHub] doit également avoir accès au référentiel que vous sélectionnez et l’autorisation d’utiliser l’exécution d’agent hébergée sur GitHub.
* Les règles d&#39;organisation ou d&#39;entreprise [!DNL GitHub], l&#39;approbation d&#39;application, l&#39;authentification unique (SSO), les autorisations de jeton et les limites d&#39;utilisation peuvent affecter votre accès.
* L&#39;utilisation de [!DNL Copilot] peut entraîner des frais en vertu de votre plan [!DNL GitHub] et de vos règles d&#39;utilisation.

>[!NOTE]
>
>Un test de connexion réussi vérifie votre identité [!DNL GitHub]. Il ne vérifie pas que vous disposez des droits [!DNL Copilot] ou de l’autorisation de créer une tâche cloud. La liste des modèles disponibles pour votre connexion ne prouve pas que chaque mode d’exécution est autorisé pour votre compte.

## Connecter [!DNL GitHub Copilot Agent] à Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

Vous pouvez connecter [!DNL GitHub Copilot Agent] à Workfront Fusion avec une connexion OAuth [!DNL GitHub] ou avec un jeton affiné [!DNL GitHub].

* [Connecter l’agent de pilote GitHub à Workfront Fusion à l’aide de GitHub OAuth](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [Connectez l’agent de pilote GitHub à Workfront Fusion à l’aide d’un jeton détaillé.](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### Connecter l’agent de pilote GitHub à Workfront Fusion à l’aide de GitHub OAuth

1. Ajoutez un module [!DNL GitHub Copilot Agent] à votre scénario.
1. Dans le champ **[!UICONTROL Authentification]**, sélectionnez **[!UICONTROL GitHub OAuth]**.
1. Cliquez sur **[!UICONTROL Ajouter]** à côté du champ **[!UICONTROL Connexion]**.
1. Renseignez les champs suivants selon vos besoins :

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Saisissez un nom pour la connexion.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Autoriser l’accès au référentiel privé]</td>
      <td>
       <p>Facultatif. Cette option est désactivée par défaut. Laissez cette option désactivée si vous utilisez uniquement le mode d’exécution <b>Attente dans Fusion</b>.</p>
       <p>Pour une application OAuth [!DNL GitHub], l’activation de cette option demande la portée large <code>repo</code>. Il n’accorde pas l’accès uniquement au référentiel que vous nommez dans le module .</p>
       <p>Si vous modifiez cette option, reconnectez-vous et approuvez la modification le [!DNL GitHub] pour qu'elle prenne effet. La désactivation de cette option ne supprime pas une subvention existante. Pour supprimer l'octroi, révoquez l'autorisation de l'application dans [!DNL GitHub].</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Champ avancé facultatif. Pour utiliser un client OAuth [!DNL GitHub] personnalisé, saisissez son identifiant client ici, ainsi que son secret client. Pour utiliser le client OAuth Workfront Fusion, laissez ce champ et le secret client vides.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Champ avancé facultatif. Si vous avez saisi un identifiant client, saisissez le secret client pour votre client OAuth [!DNL GitHub] personnalisé. N’incluez jamais de secret client dans les invites, les exemples, les captures d’écran ou les messages d’assistance.</td>
     </tr>
    </tbody>
   </table>

1. Cliquez sur **[!UICONTROL Continuer]**, connectez-vous à [!DNL GitHub] et autorisez l&#39;application.
1. Select la connexion que vous avez créée. Le module charge ses champs restants.

Par défaut, la connexion demande la <code>lecture:user</code> la portée , qui n’accorde pas en elle-même l’accès aux référentiels privés. Si vous utilisez un jeton d’utilisateur de l’application [!DNL GitHub], configurez les autorisations du référentiel et l’accès à l’installation dans [!DNL GitHub]. La sélection d’une portée OAuth n’accorde pas ces autorisations.

Workfront Fusion tente d’actualiser des informations d’identification OAuth arrivant à expiration lorsque [!DNL GitHub] a émis un jeton d’actualisation utilisable. Si les informations d’identification d’actualisation sont manquantes, ont expiré ou ont été révoquées, vous devez vous reconnecter.

### Connectez l’agent de pilote GitHub à Workfront Fusion à l’aide d’un jeton détaillé.

1. Dans [!DNL GitHub], créez un jeton d’accès personnel affiné avec un accès au référentiel et des autorisations appropriées à l’opération que vous souhaitez effectuer et que votre organisation autorise.
1. Ajoutez un module [!DNL GitHub Copilot Agent] à votre scénario.
1. Dans le champ **[!UICONTROL Authentification]**, sélectionnez **[!UICONTROL Jeton GitHub affiné]**.
1. Cliquez sur **[!UICONTROL Ajouter]** à côté du champ **[!UICONTROL Connexion]**.
1. Saisissez un nom de connexion et saisissez votre jeton dans le champ **[!UICONTROL Jeton affiné GitHub]**.
1. Cliquez sur **[!UICONTROL Continuer]**, puis sélectionnez la connexion que vous avez créée.

La connexion accepte les jetons affinés (qui commencent par <code>github_pat_</code>). Il rejette les jetons d’accès personnels classiques (qui commencent par <code>ghp_</code>).

Il vous incombe de remplacer un jeton de granularité fine lorsqu’il expire. Workfront Fusion n’actualise pas les jetons que vous fournissez.

Un jeton affiné accepté par la connexion peut ne pas être autorisé à effectuer chaque opération [!DNL Copilot]. N’accordez pas d’autorisations plus larges uniquement pour supprimer une erreur d’autorisation.

## Modules [!DNL GitHub Copilot Agent] et leurs champs

Lorsque vous configurez les modules [!DNL GitHub Copilot Agent], Workfront Fusion affiche les champs répertoriés ci-dessous. En plus de cela, des champs supplémentaires peuvent s’afficher, selon des facteurs tels que votre niveau d’accès dans l’application ou le service. Un titre en gras dans un module indique un champ obligatoire.

Si le bouton « Mapper » apparaît au-dessus d’un champ ou d’une fonction, vous pouvez l’utiliser pour définir des variables et des fonctions pour ce champ. Pour plus d’informations, consultez [Mappage d’informations d’un module à l’autre](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Bouton (bascule) de mappage](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Traiter une invite](#process-a-prompt)
* [Obtenir le statut d’exécution](#get-execution-status)

### Traiter une invite

Ce module envoie une invite à [!DNL GitHub Copilot]. Selon le mode d&#39;exécution que vous sélectionnez, le module attend une réponse textuelle ou envoie une tâche à [!DNL GitHub].

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select type de connexion à utiliser : <b>[!UICONTROL GitHub OAuth]</b> (valeur par défaut) ou <b>[!UICONTROL GitHub jeton à granularité fine]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select une connexion [!DNL GitHub] du type que vous avez sélectionné. Pour plus d’informations sur la connexion de [!DNL GitHub Copilot Agent] à Workfront Fusion, voir <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Connexion de l’agent copilote GitHub à Workfront Fusion</a> dans cet article.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Prompt]</td>
   <td>
    <p>Saisissez ou mappez le texte à envoyer. L'invite ne peut pas être vide et ne peut pas dépasser 32 Ko de données UTF-8. La limite est basée sur les octets, et non sur les caractères.</p>
    <p>L'invite est envoyée à [!DNL GitHub] et [!DNL Copilot].</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Model]</td>
   <td>Select d’un modèle. La liste des modèles dépend de votre compte [!DNL GitHub]. La valeur par défaut est <b>[!UICONTROL Automatic]</b>. Si vous sélectionnez <b>[!UICONTROL Automatic]</b>, le module ne signale pas le modèle utilisé.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Mode d'exécution]</td>
   <td>
    <p>Select mode d’exécution du module :</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> (valeur par défaut) : le module attend une réponse textuelle et la rend disponible pour les modules ultérieurs.</p>
      <p>Pour plus d’informations, voir <a href="#wait-in-fusion" class="MCXref xref">Attente dans Fusion</a>.</p></li>
     <li><p><b>[!UICONTROL Start on GitHub]</b> : le module envoie une tâche pour un référentiel [!DNL GitHub] et la renvoie après que [!DNL GitHub] a accusé réception de l’invite. Le module n’attend pas la fin de la tâche.</p>
      <p>Pour plus d’informations, voir <a href="#start-on-github" class="MCXref xref">Démarrer sur GitHub</a>.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>Si vous avez sélectionné <b>[!UICONTROL Start on GitHub]</b>, saisissez le référentiel sous la forme <code>owner/repository</code>. Ne saisissez pas d’URL ni de référentiel GitLab.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Branch]</td>
   <td>Si vous avez sélectionné <b>[!UICONTROL Start on GitHub]</b>, saisissez le nom d’une branche [!DNL GitHub] à associer à la tâche. Si vous laissez ce champ vide, la branche par défaut est utilisée. Ce champ ne crée pas de branche.</td>
  </tr>
 </tbody>
</table>

#### Attente dans Fusion

Le module attend une réponse textuelle et la rend disponible pour les modules suivants de votre scénario.

* La réponse est de type texte uniquement. Le module ne peut pas accéder aux fichiers de référentiel, exécuter des outils, créer des branches ou effectuer des validations.
* Chaque appel est indépendant. Vous ne pouvez pas reprendre une session d’attente ou la rechercher ultérieurement avec le module **[!UICONTROL Obtenir le statut d’exécution]**.
* Un ID d&#39;exécution renvoyé par le module pour ce mode ne signifie pas qu&#39;une tâche cloud [!DNL GitHub] existe.

Pour un exemple d&#39;utilisation de ce mode, voir [Exemple : utiliser une réponse de texte dans un scénario](#example-use-a-text-response-in-a-scenario).

#### Démarrer sur GitHub

Le module envoie une invite pour le référentiel que vous sélectionnez, et renvoie lorsque [!DNL GitHub] acquitte l’envoi.

* Un résultat avec le statut <code> envoyé</code> cela ne signifie pas que la tâche est terminée. Cela ne signifie pas non plus qu’une demande de branche, de validation ou d’extraction a été créée.
* L&#39;agent distant de [!DNL GitHub] peut utiliser des outils et modifier le référentiel, sous vos autorisations et politiques [!DNL GitHub]. Les limites de texte seul de **[!UICONTROL Attente dans Fusion]** ne s’appliquent pas à ce mode.
* [!DNL GitHub] gère l’exécution et la rétention de la tâche après l’envoi. L’arrêt du scénario Workfront Fusion n’annule pas la tâche distante.
* Il n’existe aucun module pour annuler une tâche distante. Workfront Fusion ne relance pas automatiquement une soumission Start.

>[!IMPORTANT]
>
>Si un envoi échoue de manière ambiguë, une tâche [!DNL GitHub] peut déjà exister. Avant de réessayer, vérifiez l&#39;historique de votre tâche [!DNL GitHub] et l&#39;ID d&#39;exécution ou l&#39;URL de la tâche renvoyés par le module. Ne configurez pas les reprises automatiques pour ce mode. Ne configurez pas la gestion des erreurs de scénario pour envoyer à nouveau une opération de démarrage sans vérifier au préalable.

Pour afficher la conversation et les résultats de la tâche, utilisez [!DNL GitHub].

#### Sortie

Le module renvoie ses résultats dans la collection **[!UICONTROL Data]**. Les champs renvoyés dépendent du mode d’exécution.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>champ</b></td>
   <td><b>Attente dans Fusion</b></td>
   <td><b>Démarrer sur GitHub</b></td>
   <td><b>Description</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>Oui</td>
   <td>Oui</td>
   <td>Pour l’Attente dans Fusion, l’identifiant de la session locale. Pour Démarrer sur GitHub, l’identifiant de la tâche [!DNL GitHub] envoyée.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connector status]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>Résultat du module. Il ne s'agit pas du statut final d'une tâche [!DNL GitHub].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Response text (Wait)]</td>
   <td>Oui</td>
   <td>Non</td>
   <td>Texte généré par [!DNL Copilot].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Requested model (Wait)]</td>
   <td>Oui</td>
   <td>Non</td>
   <td>L’identifiant du modèle qui a été demandé. Il se peut qu'il s'agisse de <code>auto</code>. Ce n'est pas nécessairement le modèle que [!DNL GitHub] a utilisé.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>Non</td>
   <td>Oui</td>
   <td>Référentiel saisi.</td>
  </tr>
  <tr>
   <td role="rowheader">URL de la tâche [!UICONTROL GitHub (le cas échéant)]</td>
   <td>Non</td>
   <td>Parfois</td>
   <td>URL de la tâche, lorsque [!DNL GitHub] en fournit une. Ne pas construire d'URL de tâche à partir de l'ID d'exécution.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Commencé le]</td>
   <td>Oui</td>
   <td>Non</td>
   <td>Date de début de l’opération.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL terminé à (attente)]</td>
   <td>Oui</td>
   <td>Non</td>
   <td>Une fois la réponse terminée.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Soumis à (Début)]</td>
   <td>Non</td>
   <td>Oui</td>
   <td>Date à laquelle la tâche a été envoyée. Il ne s’agit pas de l’heure à laquelle la tâche est terminée.</td>
  </tr>
 </tbody>
</table>

Le résultat sérialisé, y compris ses métadonnées, ne peut pas dépasser 1 MiB. Un résultat plus élevé entraîne l’échec du module. Il n’est pas tronqué.

### Obtenir le statut d’exécution

Ce module lit le statut d&#39;une tâche que vous avez démarrée le [!DNL GitHub]. Il est en lecture seule. Utilisez-le pour une tâche que **[!UICONTROL Démarrer sur GitHub]** a envoyée, et non pour une session **[!UICONTROL Attente dans Fusion]**.

Le module lit le catalogue de sessions distantes de [!DNL GitHub]. Elle ne reprend pas la tâche, n’envoie pas d’invite, n’annule pas la tâche ou ne renvoie pas le texte de réponse de la tâche cloud. Les tâches que le module peut voir dépendent de l’identité [!DNL GitHub] de la connexion. Ils ne sont pas limités aux tâches créées par cette connexion.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select type de connexion à utiliser : <b>[!UICONTROL GitHub OAuth]</b> ou <b>[!UICONTROL GitHub fine-grained token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select une connexion [!DNL GitHub]. L’identité [!DNL GitHub] doit pouvoir afficher la tâche et le référentiel.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>Saisissez le référentiel dans lequel se trouve la tâche, au format <code>owner/repository</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>Saisissez ou mappez l'ID d'exécution que le module <b>[!UICONTROL Process a prompt]</b> a renvoyé lorsque vous avez démarré la tâche.</td>
  </tr>
 </tbody>
</table>

Le module renvoie les éléments suivants dans la collection **[!UICONTROL Data]** :

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>L’identifiant d’exécution que vous avez demandé.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>Référentiel sélectionné.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Provider state available]</td>
   <td><code>true</code> si [!DNL GitHub] a fourni un état de tâche. Sinon <code>false</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub task state]</td>
   <td>État de la tâche, exactement comme [!DNL GitHub] le signale. Ce champ n’est pas renvoyé si aucun état n’est disponible. Un état manquant ou inactif ne signifie pas que la tâche est terminée.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Commencé le]</td>
   <td>Heure à laquelle [!DNL GitHub] signale que la tâche a commencé.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Mise à jour le]</td>
   <td>Heure à laquelle [!DNL GitHub] signale que la tâche a été modifiée pour la dernière fois.</td>
  </tr>
 </tbody>
</table>

Si la tâche n&#39;est pas visible, le module renvoie un <code>NOT_FOUND</code> erreur. La tâche peut ne pas encore être indexée, être inaccessible à votre connexion ou ne plus être conservée. L&#39;erreur ne prouve pas que la tâche n&#39;a jamais existé. Pour afficher la conversation et les résultats, utilisez l&#39;URL de la tâche renvoyée par **[!UICONTROL Traiter une invite]** ou l&#39;historique de votre tâche [!DNL GitHub].

## Exemple : utilisation d’une réponse texte dans un scénario

1. Ajoutez l’**[!UICONTROL agent de copilote GitHub]** > **[!UICONTROL Traitez un module d’invite]** à votre scénario.
1. Select le type d’authentification et la connexion.
1. Laissez **[!UICONTROL Modèle]** défini sur **[!UICONTROL Automatique]**, puis sélectionnez **[!UICONTROL Attente dans Fusion]** dans le champ **[!UICONTROL Mode d’exécution]**.
1. Dans le champ **[!UICONTROL Invite]**, saisissez une invite qui ne contient pas d&#39;informations sensibles. Par exemple : `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. Exécutez le module .
1. Dans le module suivant, mappez **[!UICONTROL Data]** > **[!UICONTROL Texte de réponse (attente)]**.

Le libellé de la réponse varie. N’utilisez pas **[!UICONTROL Attente dans Fusion]** pour les requêtes qui doivent inspecter un référentiel ou créer une validation.

## Délais dépassés

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

La temporisation d’un module est de 15 minutes. La temporisation inclut la validation de la connexion et le démarrage. Elle ne limite pas la durée d&#39;exécution d&#39;une tâche [!DNL GitHub].

L’augmentation du délai d’expiration ne corrige pas une erreur d’autorisations et ne donne pas à **[!UICONTROL Wait dans Fusion]** l’accès aux outils de référentiel.

## Dépannage

Les erreurs de ces modules sont nommées <code>CopilotAgentError</code>. Certaines erreurs incluent l’étape à laquelle elles se sont produites, comme la création de la session ou l’envoi rapide. Utilisez l’étape pour indiquer à un échec d’accès un délai d’expiration.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">La connexion a expiré ou une erreur d’authentification se produit</td>
   <td>Reconnectez votre connexion OAuth [!DNL GitHub] ou remplacez un jeton affiné expiré. L’actualisation ne peut pas restaurer l’accès révoqué.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur interdite, de politique ou de droit se produit</td>
   <td>Vérifiez l’éligibilité [!DNL Copilot] de votre compte, l’approbation de l’application, les autorisations de jeton et de référentiel, ainsi que les politiques [!DNL GitHub]. Une erreur 403 seule n’identifie pas la cause.</td>
  </tr>
  <tr>
   <td role="rowheader">Une temporisation se produit</td>
   <td>Demandez à votre administrateur de vérifier le délai d’expiration du module. La temporisation inclut le démarrage et la validation. Si un envoi Start on GitHub expire, vérifiez l’historique de vos tâches [!DNL GitHub] avant de le soumettre à nouveau.</td>
  </tr>
  <tr>
   <td role="rowheader">La liste des modèles ne se charge pas</td>
   <td>Vérifiez votre connexion et votre accès au service.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> à partir de Obtenir le statut d’exécution</td>
   <td>Vérifiez le référentiel, l’ID d’exécution et votre visibilité [!DNL GitHub]. La tâche peut ne pas encore être indexée ou ne plus être conservée.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur de limite de débit se produit</td>
   <td>Vérifiez votre utilisation et votre quota de [!DNL GitHub]. Ne renvoyez pas automatiquement une tâche GitHub Début ambiguë.</td>
  </tr>
  <tr>
   <td role="rowheader">Une erreur TLS ou réseau se produit</td>
   <td>Demandez à votre administrateur de vérifier les exigences en matière de certificats, de DNS, de connectivité et de proxy. Ne désactivez pas la vérification TLS.</td>
  </tr>
  <tr>
   <td role="rowheader">L'invite ou le résultat est trop grand</td>
   <td>Réduisez le contenu de l’invite ou la taille de la réponse que vous demandez. Les limites sont basées sur des octets, et non sur des caractères.</td>
  </tr>
 </tbody>
</table>

## Gestion des données

* Les invites sont envoyées à [!DNL GitHub] et [!DNL Copilot], et les résultats peuvent être transmis dans les modules ultérieurs de votre scénario.
* Les tâches distantes peuvent conserver le contexte et l&#39;historique du référentiel, sous les politiques de [!DNL GitHub]. La suppression d’une session locale ne supprime pas l’historique distant.
* Stocker les informations d’identification dans les connexions Workfront Fusion. Ne les placez jamais dans des invites, du code source, des exemples de sortie ou des captures d&#39;écran.
