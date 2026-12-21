---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: Gérer les connexions
description: Pour la plupart des applications, vous devez créer une connexion pour qu’Adobe Workfront puisse communiquer avec le service tiers donné en fonction des paramètres du scénario.
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 18%
---
# Gérer les connexions

Une connexion représente l’autorisation et les droits utilisés par Fusion pour accéder à l’application. Vous pouvez créer une ou plusieurs connexions pour chaque application et utiliser la même connexion dans plusieurs modules ou scénarios.

Vous pouvez gérer ces connexions dans la zone Connexions .

Pour plus d&#39;informations sur les connexions, consultez [Présentation de la connexion](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md).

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
   <p>Basé sur un connecteur (hérité) : pour vous connecter à des applications en dehors de la famille de produits Workfront, vous devez disposer de Workfront Fusion for Work Automation and Integration </p>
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

## Affichage et gestion des connexions

Vous pouvez gérer toutes les connexions à partir de la zone Connexions .

>[!NOTE]
>
>Les connexions appartiennent à des équipes. Si vous ne trouvez pas la connexion que vous recherchez, vérifiez que vous consultez l’équipe appropriée.
>
>Pour sélectionner une nouvelle équipe, cliquez sur le nom de l’équipe dans le volet de navigation de gauche, puis sélectionnez une nouvelle équipe.

1. Pour ouvrir la zone Connexions, cliquez sur **Icône Connexions** ![Connexions](assets/connections-icon.png) dans le volet de navigation de gauche.
1. Recherchez la connexion à gérer, puis effectuez une ou plusieurs des étapes suivantes dans la ligne pour cette connexion.
1. (Facultatif) Attribuez un environnement et un type de connexion en cliquant sur les listes déroulantes **Environnement** et **Type** et en sélectionnant une option.
1. (Facultatif) Pour afficher les autorisations accordées à Workfront Fusion pour la connexion, cliquez sur l’icône Afficher ![Afficher les autorisations de connexion](assets/view-connection-permissions.png) pour cette connexion.
1. (Facultatif) Pour renommer une connexion, mettez en surbrillance son nom et saisissez le nouveau nom.
1. (Facultatif) Pour modifier les paramètres d&#39;une connexion, tels qu&#39;un mot de passe, un secret client ou un DNS Vault, cochez la case en regard de la connexion, puis cliquez sur **Modifier** en bas de l&#39;écran. Pour plus d&#39;informations, voir [Modifier une connexion](#edit-a-connection).
1. (Facultatif) Pour réautoriser une connexion, cochez la case en regard de la connexion, puis cliquez sur **Réautoriser** en bas de l’écran.
1. (Facultatif) Pour supprimer une connexion, cochez la case en regard de la connexion, cliquez sur **Supprimer** en bas de l&#39;écran, puis cliquez sur **Vraiment ?**.
1. (Facultatif) Pour vérifier que la connexion au service a été établie avec succès, cochez la case en regard de la connexion, puis cliquez sur **Vérifier** en bas de l&#39;écran.
1. (Facultatif) Pour afficher les scénarios actifs qui utilisent cette connexion, cochez la case en regard de la connexion, puis cliquez sur **Récupérer les scénarios actifs**. Vous pouvez ensuite cliquer sur un scénario dans la liste Scénarios actifs pour y accéder.

## Modification d’une connexion

* [Modification d’une connexion](#edit-a-connection-1)
* [Modifier, réautoriser ou vérifier](#edit-reauthorize-or-verify)
* [Dépannage](#troubleshooting)

L&#39;action **Modifier** vous permet de modifier les paramètres d&#39;une connexion Veeva Vault, Adobe Workfront ou Workfront Planning existante, comme un mot de passe, un secret client, un DNS Vault ou une instance Workfront, sans créer de nouvelle connexion. Les scénarios continuent d’utiliser la même connexion, vous n’avez donc pas besoin de remapper quoi que ce soit.

Vos modifications ne sont enregistrées qu’une fois que Workfront Fusion a confirmé qu’elles fonctionnent. Si les nouvelles valeurs sont rejetées, rien n’est enregistré et la connexion continue de fonctionner avec ses paramètres précédents.

L’option Modifier n’est actuellement disponible que pour les connexions aux applications suivantes. Les connexions pour d’autres applications n’ont pas d’action Modifier. Pour les champs que vous pouvez modifier pour chaque type de connexion, voir :

* [Modification d’une connexion Veeva Vault](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Modification d’une connexion Workfront](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Modification d’une connexion Workfront Planning](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### Modification d’une connexion

>[!IMPORTANT]
>
>* Vous avez besoin d&#39;autorisations pour afficher et modifier des connexions dans l&#39;équipe. Si vous ne disposez pas de cette autorisation, l’option Modifier n’est pas visible.
>* Nous vous recommandons de préparer les nouvelles valeurs de champ avant de commencer ce processus. Les champs de type Mot de passe ne sont jamais affichés. Ils sont toujours vides dans le formulaire et doivent être saisis à nouveau, même si vous modifiez autre chose.
>* Pour les types de connexion qui ouvrent une fenêtre de connexion, autorisez les fenêtres pop-up pour Fusion dans votre navigateur.

1. Ouvrez la page **Connexions** de l&#39;équipe.
1. Select la case à cocher de la connexion à modifier.

   Une barre d’actions s’affiche en bas de l’écran avec les options **Modifier**, **Vérifier**, **Réautoriser**, **Récupérer les scénarios actifs** et **Supprimer**.
1. Cliquez sur **Modifier**.

   Un formulaire s’ouvre avec le nom de la connexion comme titre et les champs que vous pouvez modifier, remplis avec les valeurs actuelles. Les champs de mot de passe et de secret sont vides.
1. (Facultatif) Pour modifier les champs avancés, sélectionnez **Afficher les paramètres avancés**.
1. Modifiez les valeurs et saisissez à nouveau tout secret obligatoire vide.
1. Cliquer sur **Enregistrer**.

   Fusion teste la connexion avec les nouvelles valeurs. Cela prend quelques secondes.
1. (Conditionnel) Si une fenêtre de connexion s’affiche, connectez-vous et approuvez l’accès. La fenêtre se ferme et Fusion teste la connexion.

   Si la vérification réussit, le formulaire se ferme, une coche verte apparaît en regard de **Modifier** et la liste est actualisée. Les nouveaux paramètres sont enregistrés et sont utilisés par tous les scénarios de leur exécution suivante.

   Si la vérification échoue, le formulaire reste ouvert et indique la raison, par exemple « La vérification des comptes a échoué » ou une erreur de Veeva ou d’Adobe. Rien n’a été enregistré. Corrigez les valeurs et cliquez de nouveau sur **Enregistrer** ou cliquez sur **Fermer** pour conserver les paramètres précédents.

>[!TIP]
>
>Avant de modifier une connexion, cliquez sur **Récupérer les scénarios actifs** pour voir quels scénarios l’utilisent. La modification ne modifie pas ces scénarios, mais ils utilisent les nouveaux paramètres de leur exécution suivante.

### Modifier, réautoriser ou vérifier

| Action | Utilisez-le lorsque | Fonctionnement |
| --- | --- | --- |
| Modifier | Modification d’un paramètre : un nouveau mot de passe ou secret client, un DNS ou un profil Vault différent, une autre instance ou piste Workfront ou différentes portées. | Permet de modifier les paramètres, de vérifier les nouvelles valeurs et de les enregistrer uniquement si la vérification réussit. |
| Réautoriser | Les paramètres sont toujours corrects, mais l’autorisation a expiré ou a été révoquée. | Se reconnecte avec les paramètres actuels. Rien ne peut être modifié. |
| Vérifier | Il s’agit uniquement de savoir si la connexion fonctionne. | Teste la connexion avec ses paramètres actuels. Rien n’est modifié. |

### Résolution des problèmes liés à la modification des connexions

| Symptôme | Cause et solution |
| --- | --- |
| L’option Modifier n’est pas visible | La connexion ne concerne pas Veeva Vault, Adobe Workfront ou Workfront Planning, ou vous n&#39;êtes pas autorisé à modifier les connexions de cette équipe. |
| Le formulaire indique « Il n’y a rien à configurer dans cette connexion ». | Le type de connexion ne comporte aucun champ modifiable. |
| Le formulaire affiche « Échec de vérification des comptes » ou une erreur de Veeva ou Adobe | Les nouvelles valeurs ont été rejetées, par exemple un mot de passe ou un secret incorrect, un DNS Vault, un profil, un nom d’instance ou une piste. Rien n’a été enregistré. Corrigez les valeurs et enregistrez-les à nouveau. |
| Rien ne se passe après avoir cliqué sur Enregistrer pour une connexion | Le navigateur a bloqué la fenêtre de connexion. Autorisez les fenêtres contextuelles pour Fusion et enregistrez-les à nouveau. |
| Vous avez fermé la fenêtre de connexion sans avoir terminé | Rien n’a été enregistré et la connexion conserve ses paramètres précédents. Le formulaire peut toujours indiquer que la connexion a été vérifiée, car Fusion teste la connexion inchangée. Ouvrez à nouveau Modifier pour appliquer la modification. |
| L’enregistrement prend plusieurs secondes | Ceci est attendu. Fusion teste la connexion avec les nouvelles valeurs avant d’enregistrer. |

## Renouveler une connexion

Workfront Fusion obtient généralement des droits d’accès à un service donné pendant une période illimitée. Certaines applications exigent que l’autorisation d’accès soit renouvelée après un certain temps. Dans ce cas, Workfront Fusion vous avertit par e-mail peu de temps avant l’expiration de ses droits d’accès.

Pour renouveler une connexion :

1. Pour ouvrir la zone Connexions, cliquez sur **Icône Connexions** ![Connexions](assets/connections-icon.png) dans le volet de navigation de gauche.
1. Recherchez la connexion à renouveler.
1. Sur la ligne correspondant à cette connexion, cochez la case en regard de la connexion, puis cliquez sur **Réautoriser** en bas de l&#39;écran.

## Ressources

* Pour plus d’informations sur les métadonnées de connexion, telles que l’environnement et le type, consultez [Métadonnées de connexion](/help/workfront-fusion/references/connections/connection-metadata.md).
