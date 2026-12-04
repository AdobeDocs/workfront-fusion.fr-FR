---
title: Modules Adobe Experience Manager Assets
description: Avec le connecteur Adobe Experience Manager Assets pour Adobe Workfront Fusion, vous pouvez créer, charger et mettre à jour des ressources, puis copier ou déplacer des dossiers et des ressources.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
exl-id: 361e6c9c-1497-4f47-85bb-503619744968
TQID: 'https://experienceleague.adobe.com/x0Sf-4GkVLQ2JkOXOPQdmwcVWVrM8b9JF3P6LV6BE6U'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: b58ad82f-df6b-4b01-81a3-3a02ab9567a0
    internal-label: APIs
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 21dd35cc2e766e508763ad8cc784803d9b6a4f8f
workflow-type: tm+mt
source-wordcount: '4406'
ht-degree: 87%
---
# Modules Adobe Experience Manager Assets

Avec le connecteur Adobe Experience Manager Assets pour Adobe Workfront Fusion, vous pouvez créer, charger et mettre à jour des ressources, puis copier ou déplacer des dossiers et des ressources.

Pour consulter une présentation vidéo du connecteur Adobe Experience Manager Assets, consultez :

* [Adobe Experience Manager Assets](https://video.tv.adobe.com/v/3427034/){target=_blank}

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

## Conditions préalables

* Vous devez disposer d’un compte Adobe Experience Manager Assets pour utiliser ces modules.
* Vous devez configurer le flux de serveur à serveur dans l’Adobe Developer Console.

  Pour obtenir des instructions sur la configuration du flux de serveur à serveur sur l’Adobe Developer Console, consultez [Générer des jetons d’accès pour les API côté serveur](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/implementing/developing/generating-access-tokens-for-server-side-apis.html#the-server-to-server-flow?lang=fr).
* Votre compte technique Adobe Experience Manager doit disposer d’autorisations en écriture.

  Pour obtenir des instructions sur l’ajout d’autorisations d’écriture à votre compte technique Adobe Experience Manager, consultez [Informations d’identification du service](https://experienceleague.adobe.com/fr/docs/experience-manager-learn/getting-started-with-aem-headless/authentication/service-credentials) dans la documentation d’Adobe Experience Manager.

## Informations d’API d’Adobe Experience Manager Assets

Le connecteur d’Adobe Experience Manager Assets utilise les éléments suivants :

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Balise API</td> 
   <td>v1.8.61</td> 
  </tr>
 </tbody> 
 </table>

## Connecter Adobe Experience Manager Assets à Workfront Fusion {#connect-adobe-experience-manager-assets-to-workfront-fusion}

Pour créer une connexion pour vos modules Adobe Experience Manager Assets, procédez comme suit :

1. Cliquez sur Ajouter en regard de la case Connexion.

2. Sélectionnez le type de connexion que vous créez :

   * **AEM Assets as a Cloud Service**

     Cette configuration nécessite des informations de la part d’Adobe Admin Console.

   * **AEM Assets De Base**

     Cette configuration est destinée à Adobe Managed Services et nécessite un nom d’utilisateur et un mot de passe.

   * **AEM Assets serveur à serveur**

     Cette configuration nécessite des informations d’identification de serveur à serveur OAuth issues d’AEM Developer Console.

3. Remplissez les champs correspondant au type de connexion que vous créez.

   Pour AEM Assets as a Cloud Service, consultez [Configurer la connexion pour AEM Assets as a Cloud Service](#configure-the-connection-for-aem-assets-as-a-cloud-service).

   Pour AEM Assets Basic, consultez [Configuration de la connexion pour AEM Assets Basic](#configure-the-connection-for-aemassets-basic-adobe-managed-services).

   Pour AEM Assets serveur à serveur, consultez [Configuration de la connexion pour AEM Assets serveur à serveur](#configure-the-connection-for-aem-assets-server-to-server).

4. Cliquez sur **Continuer** pour enregistrer la connexion et revenir au module.


### Configurer la connexion pour AEM Assets as a Cloud Service

>[!NOTE]
>
>* Les informations relatives à ces champs sont générées dans le cadre de la configuration du flux de serveur à serveur sur l’Adobe Developer Console. Vous trouverez ces valeurs dans le fichier JSON des identifiants de service généré dans le cadre de cette configuration.
>
>   Pour obtenir des instructions sur la configuration du flux de serveur à serveur sur l’Adobe Developer Console, consultez [Générer des jetons d’accès pour les API côté serveur](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/implementing/developing/generating-access-tokens-for-server-side-apis.html#the-server-to-server-flow?lang=fr).
>
>* Votre compte technique Adobe Experience Manager doit disposer d’autorisations en écriture.
>
>   Pour obtenir des instructions sur l’ajout d’autorisations en écriture à votre compte technique Adobe Experience Manager, consultez [Informations d’identification du service](https://experienceleague.adobe.com/fr/docs/experience-manager-learn/getting-started-with-aem-headless/authentication/service-credentials) dans la documentation d’Adobe Experience Manager.


<table style="table-layout:auto"> 
          <col/>
          <col/>
          <tbody>
              <tr>
                  <td role="rowheader">Nom de la connexion</td>
                  <td>
                      <p>Saisissez un nom pour cette connexion.</p>
                  </td>
              </tr>
              <tr>
                  <td role="rowheader">Instance URL sans barre oblique finale</td>
                  <td>Saisissez l’URL de votre instance Adobe Experience Manager. N’ajoutez pas de barre oblique <code>/</code> à la fin de l’URL.</td>
              </tr>
              <tr>
                  <td role="rowheader">Options de remplissage des détails du compte</td>
                  <td>Choisissez si vous souhaitez fournir un fichier JSON décrivant les détails de votre compte ou si vous souhaitez saisir les détails manuellement.</td>
              </tr>
              <tr>
                  <td role="rowheader">Détails du compte technique au format JSON</td>
                  <td>Si vous fournissez un fichier JSON, saisissez ou collez le fichier JSON décrivant les détails de votre compte.</td>
              </tr>
              <tr>
                  <td role="rowheader">ID client</td>
                  <td>Si vous saisissez les détails manuellement, saisissez l’identifiant client généré dans la configuration de serveur à serveur.</td>
              </tr>
              <tr>
                  <td role="rowheader">Clé secrète client</td>
                  <td>Si vous saisissez les détails manuellement, saisissez le secret client généré dans la configuration serveur à serveur.</td>
              </tr>
              <tr>
                  <td role="rowheader">ID de compte technique</td>
                  <td>Si vous saisissez les détails manuellement, saisissez l’ID du compte technique. Il s’agit du champ « ID » du fichier JSON des informations d’identification client.</td>
              </tr>
              <tr>
                  <td role="rowheader">ID d’organisation</td>
                  <td class="">Si vous saisissez les détails manuellement, saisissez l’ID de votre organisation. Il s’agit du champ « Organisation » du fichier JSON des informations d’identification client.</td>
              </tr>
              <tr>
                  <td role="rowheader">Méta-portées</td>
                  <td>Saisissez les méta-portées générées dans la configuration serveur à serveur.</td>
              </tr>
              <tr>
                  <td role="rowheader">Clé privée</td>
                  <td>Saisissez la clé privée générée lors de la configuration de serveur à serveur. Pour extraire la clé privée, cliquez sur Extraire, puis saisissez le fichier à extraire et le mot de passe du fichier.</td>
              </tr>
              <tr>
                  <td role="rowheader">URL d’authentification</td>
                  <td>Saisissez l’URL d’authentification de ce compte.</td>
              </tr>
              <tr>
                  <td role="rowheader">Certificat d’autorité de certification approuvé (PEM)</td>
                  <td>Facultatif. Cliquez sur <b>Afficher les paramètres avancés</b> pour afficher ce champ. Utilisez-le si votre serveur Adobe Experience Manager utilise un certificat d’une autorité de certification privée ou un certificat auto-signé. Pour obtenir des instructions, voir <a href="#trusted-ca-certificate-pem">Certificat d'autorité de certification approuvée (PEM)</a>.</td>
              </tr>
          </tbody>
      </table>


### Configurer la connexion à AEM Assets Basic (Adobe Managed Services)

<table style="table-layout:auto"> 
        <col/>
        <col />
        <tbody>
            <tr>
                <td role="rowheader">Nom de la connexion</td>
                <td>
                    <p>Saisissez un nom pour cette connexion.</p>
                </td>
            </tr>
            <tr>
                <td role="rowheader">Instance URL sans barre oblique finale</td>
                <td>Saisissez l’URL de votre instance Adobe Experience Manager. N’ajoutez pas de barre oblique <code>/</code> à la fin de l’URL.</td>
            </tr>
            <tr>
                <td role="rowheader">Nom d’utilisateur ou d’utilisatrice</td>
                <td>Saisissez le nom d’utilisateur ou d’utilisatrice du compte AEM Assets utilisé pour cette connexion.</td>
            </tr>
            <tr>
                <td role="rowheader">Mot de passe</td>
                <td>Saisissez le mot de passe du compte AEM Assets utilisé pour cette connexion.</td>
            </tr>
            <tr>
                <td role="rowheader">Certificat d’autorité de certification approuvé (PEM)</td>
                <td>Facultatif. Cliquez sur <b>Afficher les paramètres avancés</b> pour afficher ce champ. Utilisez-le si votre serveur Adobe Experience Manager utilise un certificat d’une autorité de certification privée ou un certificat auto-signé. Pour obtenir des instructions, voir <a href="#trusted-ca-certificate-pem">Certificat d'autorité de certification approuvée (PEM)</a>.</td>
            </tr>
        </tbody>
    </table>

### Configurer la connexion de serveur à serveur AEM Assets {#configure-the-connection-for-aem-assets-server-to-server}

Vous pouvez utiliser la connexion de serveur à serveur dans les modules suivants :

* Terminer le chargement
* Copier un dossier ou une ressource
* Créer un enregistrement
* Supprimer un dossier, une ressource ou un rendu
* Obtenir une liste de dossiers
* Obtenir un stockage présigné
* Lancer le chargement
* Déplacer un dossier ou une ressource
* Mettre à jour un enregistrement
* Charger une ressource

>[!NOTE]
>
>La sélection de la connexion de serveur à serveur dans un module n’accorde pas d’autorisations AEM supplémentaires. Le compte technique doit toujours accéder à l’environnement, aux dossiers et aux opérations appropriés.

<table style="table-layout:auto"> 
        <col/>
        <col/>
        <tbody>
            <tr>
                <td role="rowheader">Nom de la connexion</td>
                <td>Saisissez un nom pour cette connexion.</td>
            </tr>
            <tr>
                <td role="rowheader">Instance URL sans barre oblique finale</td>
                <td>Saisissez l’URL de votre instance Adobe Experience Manager. N’ajoutez pas de barre oblique <code>/</code> à la fin de l’URL.</td>
            </tr>
            <tr>
                <td role="rowheader">Options de remplissage des détails du compte</td>
                <td>
                    <p>Select comment fournir vos informations d’identification :</p>
                    <ul>
                        <li><p><b>Fournir un fichier JSON</b> : collez les informations d’identification au format JSON.</p></li>
                        <li><p><b>Saisir manuellement</b> : saisissez chaque valeur dans son propre champ.</p></li>
                    </ul>
                    <p>Les connexions existantes que vous avez configurées manuellement continuent à fonctionner.</p>
                </td>
            </tr>
            <tr>
                <td role="rowheader">Détails du compte technique au format JSON</td>
                <td>
                    <p>Si vous fournissez du code JSON, collez les informations d’identification de serveur à serveur OAuth que vous avez téléchargées à partir du Developer Console AEM lorsque vous avez créé le secret client. Workfront Fusion accepte le fichier JSON brut ou le fichier JSON encapsulé dans un objet <code>integration</code>.</p>
                    <p>Le fichier JSON doit contenir les éléments suivants :</p>
                    <ul>
                        <li><p>Nom d’hôte du point d’entrée IMS</p></li>
                        <li><p>Portées OAuth</p></li>
                        <li><p>Identifiant client du compte technique</p></li>
                        <li><p>Valeur du secret client. Utilisez la valeur , et non l’identifiant du secret.</p></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <td role="rowheader">ID client</td>
                <td>Si vous saisissez les détails manuellement, saisissez l’ID client du compte technique à partir du Developer Console AEM.</td>
            </tr>
            <tr>
                <td role="rowheader">Clé secrète client</td>
                <td>Si vous saisissez les détails manuellement, saisissez la valeur du secret client à partir du Developer Console AEM. Saisissez la valeur, et non l’identifiant du secret.</td>
            </tr>
            <tr>
                <td role="rowheader">Étendues</td>
                <td>Si vous saisissez les détails manuellement, saisissez les portées OAuth pour la connexion.</td>
            </tr>
            <tr>
                <td role="rowheader">Certificat d’autorité de certification approuvé (PEM)</td>
                <td>Facultatif. Cliquez sur <b>Afficher les paramètres avancés</b> pour afficher ce champ. Utilisez-le si votre serveur Adobe Experience Manager utilise un certificat d’une autorité de certification privée ou un certificat auto-signé. Pour obtenir des instructions, voir <a href="#trusted-ca-certificate-pem">Certificat d'autorité de certification approuvée (PEM)</a>.</td>
            </tr>
        </tbody>
    </table>

### Certificat d’autorité de certification approuvé (PEM) {#trusted-ca-certificate-pem}

Les connexions AEM Assets as a Cloud Service, AEM Assets Basic et AEM Assets de serveur à serveur comportent chacune un champ avancé facultatif, **Certificat d&#39;autorité de certification approuvée (PEM)**. Il vous permet d’approuver une autorité de certification privée ou un certificat de serveur AEM autosigné. Cela s’avère principalement utile si vous utilisez un serveur Adobe Experience Manager local.

Pour utiliser ce champ :

* Collez le certificat PEM public complet, y compris ses lignes `BEGIN CERTIFICATE` et `END CERTIFICATE`.
* Pour approuver plusieurs certificats, tels qu’une autorité de certification racine et une autorité de certification intermédiaire, collez-les dans le même champ.
* Ne fournissez jamais de clé privée.
* Si votre serveur utilise un certificat normalement approuvé publiquement, laissez le champ vide.

>[!NOTE]
>
>La vérification du certificat reste activée. Le certificat du serveur doit être valide, non expiré et correspondre au nom d’hôte dans l’URL de l’instance. Fournir un certificat ne contourne pas les autorisations de liste autorisée, d’authentification ou d’AEM du réseau.


## Modules Adobe Experience Manager Assets et leurs champs

Lorsque vous configurez les modules Adobe Experience Manager Assets, Workfront Fusion affiche les champs répertoriés ci-dessous. En plus de ces élements, des champs Adobe Experience Manager Assets supplémentaires peuvent s’afficher, selon votre niveau d’accès dans l’application ou le service, par exemple. Un titre en gras dans un module indique un champ obligatoire.

Si le bouton « Mapper » apparaît au-dessus d’un champ ou d’une fonction, vous pouvez l’utiliser pour définir des variables et des fonctions pour ce champ. Pour plus d’informations, consultez [Mappage d’informations d’un module à l’autre](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Bouton (bascule) de mappage](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Opérations de fichiers](#files-operations)
* [Autre](#other)
* [Ressources (API de création)](#assets-author-api)
* [Événements (API de création)](#events-author-api)
* [Métadonnées (API de création)](#metadata-author-api)
* [Importer (API de création)](#import-author-api)
* [Relations (API de création)](#relations-author-api)
* [Dossiers (API de dossiers)](#folders-folders-api)

### Opérations de fichiers

* [Terminer le chargement](#complete-upload)
* [Obtenir un stockage présigné](#get-presigned-storage)
* [Lancer le chargement](#initiate-upload)
* [Charger une ressource](#upload-an-asset)

#### Terminer le chargement

Ce module d’action termine un chargement initié, une fois toutes les parties du fichier chargées.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nom du fichier</td> 
   <td> <p>Saisissez ou mappez un nom pour le fichier chargé.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Jeton de chargement</td> 
   <td>Saisissez ou mappez le jeton de chargement pour le fichier binaire, comme fourni lors de l’initialisation.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type MIME</td> 
   <td>Saisissez ou mappez le type MIME du fichier terminé.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">URI complet</td> 
   <td>Saisissez ou mappez l’URI complet sur le fichier.</td> 
  </tr> 
 </tbody> 
</table>


#### Obtenir un stockage présigné

Ce module d’action crée une URL présignée temporaire pour charger ou télécharger des fichiers en toute sécurité à partir d’AEM sans avoir besoin d’informations d’identification directes.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type de recherche</td> 
   <td> <p>Indiquez si vous souhaitez rechercher la ressource en fonction de son chemin d’accès ou de son identifiant.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ressource</td> 
   <td>Saisissez le chemin d’accès à la ressource.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">UDID</td> 
   <td>Saisissez ou mappez l’UDID de la ressource.</td> 
  </tr> 
 </tbody> 
</table>

#### Lancer le chargement

Ce module d’action lance un chargement.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Destination</td> 
   <td> <p>Sélectionnez le dossier où vous souhaitez charger un fichier.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nom du fichier</td> 
   <td> <p>Saisissez ou mappez un nom pour le fichier chargé.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Taille de fichier max</td> 
   <td>Saisissez ou mappez la taille, en octets, du fichier chargé.</td> 
  </tr> 
 </tbody> 
</table>


#### Charger une ressource

Ce module d’action charge une ressource dans votre compte Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Destination</td> 
   <td> <p>Sélectionnez le dossier dans lequel vous souhaitez charger une ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Fichier source</td> 
   <td>Saisissez ou mappez le nom et les données du fichier source.</td> 
  </tr> 
 </tbody> 
</table>

### Autre


* [Copier un dossier ou une ressource](#copy-a-folder-or-asset)
* [Créer un enregistrement](#create-a-record)
* [Supprimer un dossier, une ressource ou un rendu](#delete-a-folder-asset-or-rendition)
* [Obtenir une liste de dossiers](#get-a-folder-listing)
* [Effectuer un appel API personnalisé](#make-a-custom-api-call)
* [Déplacer un dossier ou une ressource](#move-a-folder-or-asset)
* [Mettre à jour un enregistrement](#update-a-record)



#### Copier un dossier ou une ressource

Ce module d’action copie un dossier ou une ressource vers un autre emplacement de votre compte Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type d’enregistrement</td> 
   <td> <p>Sélectionnez si vous souhaitez copier un dossier ou une ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dossier / Ressource</td> 
   <td>Sélectionnez ou mappez le dossier ou la ressource que vous souhaitez copier.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Chemin de destination</td> 
   <td>Sélectionnez ou mappez le chemin d’accès à l’emplacement du nouveau dossier ou de la nouvelle ressource.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nom du dossier copié / de la ressource copiée</td> 
   <td>Saisissez un nom pour le nouveau dossier ou la nouvelle ressource. Le nom du dossier qui s’affiche dans Adobe Experience Manager Assets est le même que le nom d’origine. Le nom saisi ici apparaît dans l’URL du nouveau dossier ou de la nouvelle ressource.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Copier les enfants</td> 
   <td>Si vous copiez un dossier, activez cette option pour copier les sous-dossiers ou les ressources du dossier.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Remplacer</td> 
   <td>Activez cette option pour écraser les dossiers ou ressources de l’emplacement de destination portant le même nom que le dossier ou la ressource en cours de copie.</td> 
  </tr> 
 </tbody> 
</table>



#### Créer un enregistrement

Ce module d’action crée un dossier ou un commentaire de ressource.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type d’objet</td> 
   <td> <p>Indiquez si vous souhaitez créer un dossier ou un commentaire sur une ressource.</p> 
    <ul> 
     <li> <p>Dossier</p> <p>Remplissez les champs suivants :</p> 
      <ul> 
       <li> <p>Nom</p> <p>Saisissez un nom pour le dossier. Ce nom apparaîtra dans le chemin d’accès au fichier, il ne doit donc pas comporter d’espaces ou d’autres caractères. </p> </li> 
       <li> <p>Titre</p> <p>Saisissez un titre pour le dossier, qui peut être affiché à la place du nom.</p> </li> 
      </ul> </li> 
     <li> <p>Commentaire sur la ressource</p> <p>Remplissez les champs suivants :</p> 
      <ul> 
       <li> <p>Sélection de ressource</p> <p>Sélectionnez ou mappez l’ID de la ressource à laquelle vous souhaitez ajouter un commentaire.</p> </li> 
       <li> <p>Commentaire</p> <p>Saisissez le texte du commentaire.</p> </li> 
      </ul> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

#### Supprimer un dossier, une ressource ou un rendu

Ce module d’action supprime un dossier, une ressource ou un rendu.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type d’enregistrement</td> 
   <td> <p>Indiquez si vous souhaitez supprimer un dossier, une ressource ou un rendu.</p> 
    <ul> 
     <li> <p>Dossier</p> <p>Sélectionnez le dossier à supprimer en sélectionnant les dossiers dans son chemin d’accès.</p> </li> 
     <li> <p>Ressource</p> <p>Choisissez la ressource en sélectionnant les dossiers dans son chemin, puis la ressource à supprimer.</p> </li> 
     <li> <p>Rendu</p> <p>Sélectionnez le rendu en sélectionnant les dossiers dans son chemin d’accès.</p> <p>Saisissez ou mappez le nom du rendu.</p> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

#### Obtenir une liste de dossiers

Ce module d’action permet de récupérer une représentation d’un dossier existant et de ses entités enfant (dossiers ou ressources).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dossier</td> 
   <td>Sélectionnez ou mappez le dossier que vous souhaitez récupérer. Pour ajouter des sous-dossiers au chemin d’accès, cliquez sur l’icône Plus et sélectionnez le sous-dossier.</td> 
  </tr> 
 </tbody> 
</table>

#### Effectuer un appel API personnalisé

Ce module d’action effectue un appel API personnalisé à l’API Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>URL</p> </td> 
   <td> <p>Saisissez un chemin d’accès relatif à l’URL de base Adobe Experience Manager.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Méthode</p> </td> 
   <td> <p>Sélectionnez la méthode de requête HTTP dont vous avez besoin pour configurer l’appel API. Pour plus d’informations, consultez <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Méthodes de requête HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">En-têtes</td> 
   <td> <p>Ajoutez les en-têtes de la requête sous la forme d’un objet JSON standard.</p> <p>Par exemple, <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion ajoute automatiquement des en-têtes d’autorisation.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Chaîne de requête</td> 
   <td> <p>Saisissez la chaîne de requête. Pour chaque paire clé/valeur, cliquez sur <b>Ajouter un élément</b> et saisissez la clé et la valeur.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Corps</td> 
   <td> <p>Ajoutez le contenu du corps de l’appel API sous la forme d’un objet JSON standard.</p> <p>Note :  <p>Lorsque vous utilisez des instructions conditionnelles telles que <code>if</code> dans votre JSON, placez les guillemets à l’extérieur de l’instruction conditionnelle.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

#### Déplacer un dossier ou une ressource

Ce module d’action déplace la ressource ou le dossier au chemin d’accès donné vers un nouvel emplacement.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type d’enregistrement</td> 
   <td> <p>Indiquez si vous souhaitez déplacer un dossier ou une ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dossier / Ressource</td> 
   <td>Sélectionnez ou mappez le dossier ou la ressource que vous souhaitez déplacer.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Chemin de destination</td> 
   <td>Sélectionnez ou mappez le chemin d’accès à l’emplacement vers lequel vous souhaitez déplacer le dossier ou la ressource.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nom du dossier déplacé / de la ressource déplacée</td> 
   <td>Saisissez un nouveau nom pour le dossier déplacé ou la ressource déplacée. Le nom du dossier qui s’affiche dans Adobe Experience Manager Assets est le même que le nom d’origine. Le nom saisi ici apparaît dans l’URL du dossier déplacé ou de la ressource déplacée.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Remplacer</td> 
   <td>Activez cette option pour remplacer les dossiers ou ressources de l’emplacement de destination portant le même nom que le dossier ou la ressource en cours de déplacement.</td> 
  </tr> 
 </tbody> 
</table>

#### Mettre à jour un enregistrement

Ce module d’action met à jour un enregistrement existant.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type d’enregistrement</td> 
   <td> <p>Indiquez si vous souhaitez supprimer les métadonnées ou un rendu de la ressource.</p> 
    <ul> 
     <li> <p>Métadonnées de la ressource</p> 
      <ul> 
       <li> <p>Sélectionnez la ressource dont vous souhaitez mettre à jour les métadonnées.</p> </li> 
       <li> <p>Saisissez le nouveau titre de la ressource.</p> </li> 
      </ul> </li> 
     <li> <p>Rendu de la ressource</p> 
      <ul> 
       <li> <p>Sélectionnez la ressource dont vous souhaitez mettre à jour le rendu.</p> </li> 
       <li> <p>Sélectionnez un fichier source à partir d’un module précédent ou mappez le nom et les données du fichier source.</p> </li> 
      </ul> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

### Ressources (API de création)

* [Supprimer la ressource](#delete-asset)
* [Obtenir le statut du traitement](#get-job-status)

#### Supprimer la ressource

Ce module d’action supprime une seule ressource par son ID.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource que vous souhaitez supprimer.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Forcer</td> 
   <td>Activez cette option pour forcer la suppression de la ressource, même si elle est référencée.</td> 
  </tr> 
 </tbody> 
</table>

#### Obtenir le statut du traitement

Ce module d’action obtient le statut actuel d’un traitement asynchrone.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID du traitement</td> 
   <td> <p>Saisissez ou mappez l’ID du traitement pour lequel vous souhaitez obtenir le statut.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Événements (API de création)

#### Surveiller les événements

Ce module déclencheur lance un scénario lorsqu’un événement se produit dans AEM Assets.

Le module contient un seul champ : Webhook. Sélectionnez un webhook existant à utiliser pour ces événements ou créez-en un.

Pour créer un webhook :

1. Cliquez sur **Ajouter** à côté du champ Webhook.
1. Remplissez les champs suivants :

   <table>
     <col/>
     <col/>
     <tbody>
       <tr>
         <td role="rowheader">Nom du webhook</td>
        <td>Saisissez un nom pour ce webhook.</td>
       </tr>
       <tr>
         <td role="rowheader">Connexion</td>
        <td>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</td>
       </tr>
     </tbody>
   </table>

1. Cliquez sur Enregistrer pour enregistrer le webhook et revenir au module.


### Métadonnées (API de création)

* [Obtenir les métadonnées d’une ressource](#get-asset-metadata)
* [Mettre à jour les métadonnées d’une ressource](#update-asset-metadata)

#### Obtenir les métadonnées d’une ressource

Ce module d’action récupère les métadonnées sur la ressource spécifiée.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource pour laquelle vous souhaitez obtenir les métadonnées.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Mettre à jour les métadonnées d’une ressource

Ce module d’action met à jour les métadonnées de la ressource spécifiée.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource dont vous souhaitez mettre à jour les métadonnées.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Mises à jour</td> 
   <td> <p>Pour chaque élément de métadonnées à mettre à jour, cliquez sur <b>Ajouter un élément</b> et sélectionnez l’opération. Les autres champs de la boîte de dialogue Ajouter un élément dépendent de l’opération sélectionnée.</p> </td> 
  </tr> 
 </tbody> 
</table>


### Importer (API de création)

* [Obtenir les résultats du traitement d’importation](#get-import-job-results)
* [Obtenir le statut du traitement d’importation](#get-import-job-status)
* [Charger une ressource à partir d’une URL](#upload-an-asset-from-a-url)

#### Obtenir les résultats du traitement d’importation

Ce module d’action récupère les résultats du traitement d’importation.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID du traitement d’importation</td> 
   <td> <p>Saisissez ou mappez l’ID du traitement pour lequel vous souhaitez récupérer des résultats.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Obtenir le statut du traitement d’importation

Ce module d’action récupère le statut du traitement d’importation spécifié.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID du traitement d’importation</td> 
   <td> <p>Saisissez ou mappez l’ID du traitement pour lequel vous souhaitez récupérer le statut.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Charger une ressource à partir d’une URL

Ce module d’action charge une nouvelle ressource en important les fichiers des URL spécifiées.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Titre</td> 
   <td> <p>Saisissez ou mappez un titre pour la ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Description</td> 
   <td> <p>Saisissez ou mappez une description pour la ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objet</td> 
   <td> <p>Saisissez ou mappez un objet pour la ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Créateur ou créatrice</td> 
   <td> <p>Saisissez ou mappez la personne qui a créé la ressource.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Date d’expiration</td> 
   <td> <p>Saisissez ou mappez la date d’expiration de la ressource.</p><p>Pour une liste des formats de date et d’heure pris en charge, consultez la section <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Coercition de type</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Métadonnées personnalisées</td> 
   <td> <p>Pour chaque élément des métadonnées personnalisées à ajouter à la ressource, cliquez sur <b>Ajouter un élément</b> et saisissez le nom et la valeur des métadonnées.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Chemin ou ID du dossier</td> 
   <td> <p>Indiquez si vous souhaitez spécifier le dossier de destination par son chemin d’accès ou son ID, puis sélectionnez le chemin d’accès ou saisissez l’ID.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Fichiers à importer</td> 
   <td> <p>Pour chaque fichier à importer, cliquez sur <b>Ajouter un élément&lt;/&gt; et renseignez les détails du fichier. <code>Title</code> </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"></td> 
   <td> <p></p> </td> 
  </tr> 
 </tbody> 
</table>

### Relations (API de création)

* [Créer des relations de ressources](#create-asset-relations)
* [Supprimer la relation de ressource](#create-asset-relations)
* [Obtenir les types de relations de ressource](#get-asset-relation-types)
* [Obtenir les relations de ressource](#get-asset-relations)

#### Créer des relations de ressources

Ce module d’action crée des relations de ressource pour la ressource sélectionnée.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource à laquelle vous souhaitez associer d’autres ressources.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ressources associées</td> 
   <td> <p>Pour chaque ressource que vous souhaitez associer à la ressource sélectionnée, cliquez sur <b>Ajouter un élément</b> et saisissez ou mappez l’ID de la ressource et le type de relation.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Supprimer la relation de ressource

Ce module d’action supprime une relation de ressource pour une ressource.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource à partir de laquelle vous souhaitez supprimer une relation.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ressources associées</td> 
   <td> <p>Saisissez ou mappez le type de relation que vous souhaitez supprimer.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Fournir un ID spécifique de la ressource associée à supprimer</td> 
   <td> <p>Cochez cette case pour supprimer une relation spécifique. Si cette case est décochée, toutes les relations du type sélectionné sont supprimées.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource associée</td> 
   <td> <p>Si vous supprimez une relation spécifique, saisissez ou mappez l’ID de la relation à supprimer.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Obtenir les types de relations de ressource

Ce module répertorie les types de relations de ressource qui existent pour la ressource spécifiée.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource pour laquelle vous souhaitez répertorier les types de relation.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Obtenir les relations de ressource

Ce module répertorie les relations de ressource pour la ressource spécifiée.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de ressource</td> 
   <td> <p>Saisissez ou mappez l’ID de la ressource pour laquelle vous souhaitez répertorier les relations.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Types de relation</td> 
   <td> <p>Saisissez ou mappez une liste séparée par des virgules des types de relations pour lesquels vous souhaitez répertorier les relations.</p> </td> 
  </tr> 
 </tbody> 
</table>



### Dossiers (API de dossiers)

* [Créer des dossiers](#create-folders)
* [Supprimer un dossier par ID](#delete-a-folder-by-id)
* [Supprimer des dossiers par chemin](#delete-folders-by-path)
* [Obtenir les résultats du traitement des dossiers](#get-folders-job-results)
* [Obtenir le statut du traitement des dossiers](#get-folders-job-status)
* [Répertorier les dossiers](#list-folders)

#### Créer des dossiers

Ce module d’action crée un dossier dans Adobe Experience Manager Assets.



<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dossiers à créer</td> 
   <td> <p>Pour chaque dossier à créer, cliquez sur <b>Ajouter un élément</b> et saisissez les informations suivantes :</p>
   <ul>
   <li><b>Nouvel emplacement de dossier</b><p>Sélectionnez le chemin jusqu’à l’emplacement où vous souhaitez créer un dossier.</p></li>
       <li> <b>Nom</b> <p>Saisissez un nom pour le dossier. Ce nom apparaîtra dans le chemin d’accès au fichier, il ne doit donc pas comporter d’espaces ou d’autres caractères. </p> </li> 
       <li> <b>Titre</b> <p>Saisissez un titre pour le dossier, qui peut être affiché à la place du nom.</p> </li> 
   </ul> </td> 
  </tr> 
 </tbody> 
</table>

#### Supprimer un dossier par ID

Ce module d’action supprime le dossier Adobe Experience Manager Assets avec l’ID spécifié.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de dossier</td> 
   <td> Saisissez ou mappez l’ID du dossier à supprimer.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Supprimer les sous-dossiers</td> 
   <td> Activez cette option pour supprimer le dossier et tous ses sous-dossiers.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Forcer</td> 
   <td> Activez cette option pour forcer la suppression des dossiers, même s’ils sont référencés.</td>
  </tr> 
 </tbody> 
</table>

#### Supprimer des dossiers par chemin

Ce module d’action supprime les dossiers Adobe Experience Manager Assets aux chemins spécifiés.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Chemins du dossier</td> 
   <td>Pour chaque dossier à supprimer, cliquez sur <b>Ajouter un élément</b> et sélectionnez le chemin du dossier.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Supprimer les sous-dossiers</td> 
   <td> Activez cette option pour supprimer le dossier et tous ses sous-dossiers.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Forcer</td> 
   <td> Activez cette option pour forcer la suppression de la ressource, même si elle est référencée.</td>
  </tr> 
 </tbody> 
</table>

#### Obtenir les résultats du traitement des dossiers

Ce module récupère les résultats d’un traitement asynchrone créé par l’API de dossier Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID du traitement</td> 
   <td> Saisissez ou mappez l’ID du traitement pour lequel vous souhaitez récupérer des résultats.</td>
  </tr> 
 </tbody> 
</table>

#### Obtenir le statut du traitement des dossiers

Ce module récupère le statut d’un traitement asynchrone créé par l’API de dossier Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID du traitement</td> 
   <td> Saisissez ou mappez l’ID du traitement pour lequel vous souhaitez récupérer le statut.</td>
  </tr> 
 </tbody> 
</table>


#### Répertorier les dossiers

Ce module répertorie les sous-dossiers d’un dossier spécifié.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connexion</td> 
   <td> <p>Pour plus d’informations sur la connexion de votre compte Adobe Experience Manager Assets à Workfront Fusion, consultez <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Connecter Adobe Experience Manager Assets à Workfront Fusion</a> dans cet article.</p> </td> 
   </tr> 
   <tr> 
   <td role="rowheader">Chemin ou ID du dossier</td> 
   <td> <p>Indiquez si vous souhaitez spécifier le dossier de destination par son chemin d’accès ou son ID, puis sélectionnez le chemin d’accès ou saisissez l’ID.</p> </td> 
  </tr> 
 </tbody> 
</table>

<!--
i! I added a lot of modules to the AEM Assets connector and we need new documentation for them. The connector is available in the QA environment. Heres the added modules and a brief description of them, more info about them can be found in the Assets Author Api docs and the Folders Api docs. Im not fully confident that i kept all the best practices for naming things :sweat_smile:, i hope you can take a look at that as well. Let me know if theres anything i can tell about the modules and thanks again in advance!
Author API
Assets
Delete Asset
Deletes an asset when provided an Asset ID, There is a force parameter that when toggled will delete the folder regardless if it's referenced.
Return either nothing if the deletion takes less than a few seconds or a job ID which can be used in another module to track the job of deleting the folder.
Get assets job status
Given an assets job ID will return the state that the job is currently in (PROCESSING, COMPLETED, etc.)
Events
AEM Assets events
The costumer can create a web hook in this module and register it in the Adobe admin console
Metadata
Get asset metadata
Given asset ID returns assets metadata.
Update asset metadata
Given asset ID, there are 6 patch operations that can be done with the metadata. The operations are visible in the module as well as the documentation.
Import
Get import job results
Given Job ID returns it's result.
Get import job status
Given Job ID returns its status.
Upload an asset from url
Takes global metadata which applies to all the assets and local ones which apply individually.In both it is also possible to specify custom metadata.
Also takes the folder path or folder ID to place the assets there and url-s of the assets.
Relations
Create asset relation
Given asset ID and a list of related asset ID as well as the relation types creates those relationships.
Delete asset relations
Given asset ID and relation type deletes all relations of that type. Can also specify a related asset to target only that.
 there is a checkbox that is checked by default and when unchecked reveals a field where the user can specify the related user ID.
Get asset relation types
Given asset ID returns all the relation types that the asset has.
Get asset relations
Given asset ID returns all relations. Can also specify a specific type of relation.
Folders API
Create folders
Given a list of folders with their path, name, title, creates them.
Delete a folder by ID
Given Folder ID deletes the folder. There is also a way to specify if it should delete folders recursively and if it should be forced.
Return either nothing if the deletion takes less than a few seconds or a job ID which can be used in another module to track the job of deleting the folder.
Delete folders by path
Given a list of paths, deletes everything in them. There is also a way to specify if it should delete folders recursively and if it should be forced.
Return either nothing if the deletion takes less than a few seconds or a job ID which can be used in another module to track the job of deleting the folder.
Get folders job results
Given job ID returns its result.
Get folders job status
Given job ID returns its status.
List Folders
List folders under the given folder. In the module you can choose the root folder either by ID or by Path.
-->

