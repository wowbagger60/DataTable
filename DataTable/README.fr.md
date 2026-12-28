# DataTable

[English](README.md) | [Deutsch](README.de.md) | Français | [Português (Brasil)](README.pt.md)

Module pour la visualisation par tuiles d’IP-Symcon, de Ueli Schweizer / Cassanis Automation.
Préfixe : `DATAT`.

DataTable gère un petit ensemble de données structurées, par exemple des données
de clients, une liste d’anniversaires ou un carnet de bord de véhicule. Les champs
sont définis dans la configuration de l’instance, les enregistrements sont modifiés
dans une tuile HTML. Plusieurs clients peuvent travailler en même temps.

## Table des matières

1. [Prérequis](#1-prérequis)
2. [Installation et premier test](#2-installation-et-premier-test)
3. [Champs](#3-champs)
4. [Titre de l’enregistrement et ordre de tri](#4-titre-de-lenregistrement-et-ordre-de-tri)
5. [Tuile](#5-tuile)
6. [Modifier la définition des champs](#6-modifier-la-définition-des-champs)
7. [Fonctions de script](#7-fonctions-de-script)
8. [Limites](#8-limites)
9. [Soutien](#9-soutien)
10. [Historique des versions](#10-historique-des-versions)

## 1. Prérequis

- IP-Symcon 8.1 ou version ultérieure.
- DataTable s’affiche comme une tuile normale. À partir de la version 9.1, il peut
  aussi être affiché en plein écran.

## 2. Installation et premier test

1. Installer la bibliothèque via le Module Store ou Module Control et créer une
   instance DataTable.
2. Sous « Champs clés », ajouter au moins un champ, p. ex. nom `code`, type String.
3. Sous « Champs de données », ajouter d’autres champs, p. ex. `text`, type String,
   affichage sur plusieurs lignes.
4. Appliquer. Afficher l’instance comme tuile dans la visualisation.
5. Créer un enregistrement avec « Nouveau » et l’enregistrer.

## 3. Champs

La configuration comporte deux listes :

- Les **champs clés** identifient un enregistrement. Leur ordre est l’ordre dans la
  clé ; deux enregistrements ne peuvent pas avoir la même clé.
- Les **champs de données** contiennent les autres valeurs.

Chaque champ a un ID fixe (`f1`, `f2`, …), attribué automatiquement et non
modifiable. Les enregistrements stockent leurs valeurs sous cet ID ; un champ peut
donc être renommé sans perte de données.

### Réglages généraux

| Réglage | Signification |
|---|---|
| Nom | Nom technique pour le titre de l’enregistrement, l’ordre de tri et les fonctions de script. Commence par une lettre ; les lettres, les chiffres, `_` et `-` sont autorisés. Doit être unique. |
| Type | String, Integer, Float ou Boolean |
| Obligatoire | Champs de données uniquement : le champ ne doit pas être vide. Les champs clés sont toujours obligatoires. |
| Valeur par défaut | Valeur d’un nouvel enregistrement. Boolean : `true`/`false` (aussi `1`/`0`, `yes`/`no`, `on`/`off`). |
| Libellé | Texte dans la tuile. Vide : le nom. |
| Formulaire de saisie | Champs de données uniquement : « Modifiable », « Lecture seule » ou « Masqué ». Les champs en lecture seule et masqués sont destinés aux valeurs définies par un script, p. ex. des statistiques ou des valeurs générées ; la tuile affiche un champ en lecture seule sans le modifier, un champ masqué n’apparaît pas dans l’enregistrement (il peut toutefois être une colonne de la liste). Lors de l’enregistrement depuis la tuile, leur valeur stockée est conservée ; les nouveaux enregistrements créés dans la tuile reçoivent la valeur par défaut, et « Obligatoire » n’y est pas vérifié. |
| Onglet | Champs de données uniquement : les champs ayant le même onglet sont affichés ensemble. |
| Ligne de séparation au-dessus | Champs de données uniquement : ligne au-dessus du champ |
| Dans la liste | Le champ est une colonne de la liste. Sans aucun champ de liste, les champs clés sont affichés. |
| Titre de colonne dans la liste | Titre plus court pour la colonne de la liste. Vide : le libellé. |

### Réglages dépendant du type

La boîte de dialogue n’affiche que les réglages qui correspondent au type du champ ;
elle s’adapte lorsque le type, l’affichage ou les options changent :

| Réglage | S’applique à |
|---|---|
| Affichage | String : une ligne, plusieurs lignes ou date. Integer : nombre, date, heure ou date et heure |
| Lignes | Champs de données, String sur plusieurs lignes : hauteur initiale |
| Options | String (une ligne), Integer (nombre), Boolean : transforme le champ en sélection |
| Minimum, maximum | Float, Integer (nombre) sans options |
| Décimales | Float |
| Préfixe, suffixe | Integer (nombre), Float, p. ex. `CHF` ou `%` |
| Clé sensible à la casse | Champs clés de type String |
| Filtre dans la liste | Champs avec options et champs Boolean |

Les options sont saisies sous la forme `valeur=Libellé; valeur2=Libellé 2` ou une par
ligne. Sans `=`, la valeur et le libellé sont identiques. Les valeurs doivent
correspondre au type, p. ex. `1=Bas; 2=Haut` pour un Integer ou
`true=Terminé; false=Ouvert` pour un Boolean.

Un Integer affiché comme date, heure ou date et heure contient un horodatage Unix en
secondes (p. ex. `time()`), comme les profils Symcon `~UnixTimestamp…`. La tuile
l’affiche et le saisit dans l’heure locale de l’appareil. « Date » enregistre minuit ;
« Heure » conserve la date de la valeur précédente, une nouvelle valeur reçoit la date
du jour. Le tri suit l’horodatage. La valeur par défaut et les fonctions de script
acceptent, outre le nombre, des textes comme `2026-12-24`, `24.12.2026 18:30` ou
`18:30` (aujourd’hui).

Un seul champ peut servir de filtre. Les champs Boolean sans options sont filtrés par
oui/non.

Par défaut, les clés String ne distinguent pas les majuscules des minuscules : `Paris`
et `paris` sont la même clé.

Pour déplacer un champ entre les champs clés et les champs de données, supprimez-le
dans une liste et ajoutez-le sous le même nom dans l’autre. Ses valeurs sont
conservées.

## 4. Titre de l’enregistrement et ordre de tri

**Titre de l’enregistrement :** le titre d’un enregistrement dans la tuile, dans la
confirmation de suppression et dans « Copie de … ». Les champs sont insérés avec
`{name}`, par exemple `{lastname} {firstname} ({customer-no})`. Les espaces réservés
inconnus apparaissent comme texte ; une faute de frappe reste donc visible. Vide : les
valeurs des champs clés, séparées par « · ».

**Ordre de tri :** l’ordre de la liste dans la tuile ; il n’a pas d’effet sur les
données stockées ni sur les fonctions de script. Noms de champs séparés par des
virgules, p. ex. `city, lastname`. Un `-` devant le nom trie par ordre décroissant :
`-date, vehicle`. Tous les champs sont autorisés. Les champs clés non mentionnés sont
ajoutés par ordre croissant, l’ordre est donc toujours univoque. Vide : les champs
clés, par ordre croissant. Un nom inconnu met l’instance en état d’erreur.

Dans la tuile, un clic sur un en-tête de colonne trie selon cette colonne jusqu’au
rechargement de la tuile.

## 5. Tuile

La présentation dépend de la taille de la tuile :

| Taille | Affichage |
|---|---|
| Grande | Liste et enregistrement côte à côte |
| Moyenne | Liste ou enregistrement, avec « ‹ » pour revenir à la liste |
| Petite | Titre, nombre d’enregistrements et, s’il existe un champ de filtre, le nombre par valeur |

Fonctions :

- Recherche dans les colonnes de la liste et dans tous les champs de texte non masqués.
- La liste affiche d’abord 200 lignes ; « Afficher 200 de plus » en ajoute d’autres.
- Filtre selon le champ de filtre. « Nouveau » reprend la valeur de filtre choisie.
- Nouveau, copier, supprimer ; enregistrement précédent et suivant dans la liste
  actuelle.
- Enregistrer avec « Enregistrer » ou Ctrl+S / Cmd+S. Les saisies non enregistrées ne
  sont pas abandonnées sans confirmation.

Plusieurs clients peuvent modifier les données en même temps. Chaque enregistrement
stocké a une révision. Si un enregistrement a été modifié ou supprimé entre-temps par
un autre client, rien n’est écrasé sans avertissement : la tuile propose de recharger,
d’écraser ou de recréer l’enregistrement. Si un script ne modifie que des champs en
lecture seule ou masqués, ce n’est pas un conflit : la tuile reprend les nouvelles
valeurs et conserve les saisies dans les champs modifiables.

La tuile reprend les couleurs de la visualisation, y compris en mode sombre. Les textes
suivent la langue d’IP-Symcon (anglais, allemand, français, portugais du Brésil). Les
nombres et les dates sont affichés dans le format du système sur lequel la tuile est
affichée. Les libellés des options sont des données de l’utilisateur et apparaissent
tels qu’ils ont été saisis.

## 6. Modifier la définition des champs

Lors de l’application de la définition des champs, les enregistrements existants sont
convertis :

- Un changement de type convertit les valeurs, p. ex. d’Integer en String.
- Les nouveaux champs reçoivent la valeur par défaut.

La modification est refusée si une valeur ne peut pas être convertie, si un champ clé
serait vide ou si deux enregistrements recevraient la même clé. L’instance affiche
alors le statut 203 et la raison en haut du formulaire de configuration ; les données
restent inchangées. Corrigez la définition, p. ex. avec une valeur par défaut pour un
nouveau champ clé.

| Statut | Signification |
|---|---|
| 102 | Actif |
| 201 | La définition des champs n’est pas valide (la raison figure dans le formulaire) |
| 202 | Aucun champ défini |
| 203 | Les données ne correspondent pas à la nouvelle définition des champs |
| 204 | Le stockage des données (objet média) est absent, illisible ou non inscriptible |

## 7. Fonctions de script

Toutes les fonctions renvoient un tableau contenant au moins `Status` et `Message`.
`Status === 0` signifie que l’opération a réussi ; sinon, `Message` indique la raison.
Les champs sont désignés par leur nom (la casse n’a pas d’importance). Les valeurs sont
vérifiées et converties comme dans la tuile : type, champ obligatoire, minimum/maximum
et options.

```php
$r = DATAT_AddRecord($id, ['customer-no' => 1042, 'name' => 'Muster', 'city' => 'ZH']);
$key = $r['Key'];

$r = DATAT_GetRecord($id, ['customer-no' => 1042]);
if ($r['Status'] === 0) {
    $record = $r['Record'];          // ['customer-no' => 1042, 'name' => 'Muster', ...]
}

$r = DATAT_ModifyRecord($id, ['customer-no' => 1042, 'city' => 'BE']);
$r = DATAT_ModifyRecord($id, ['customer-no' => 1043], $key);   // modifier la clé
$r = DATAT_DeleteRecord($id, ['customer-no' => 1043]);
```

| Fonction | Résultat |
|---|---|
| `DATAT_GetRecord($id, $KeyValues)` | `Key`, `Record` (`false` si introuvable) |
| `DATAT_AddRecord($id, $Record)` | `Key`. Les champs non fournis reçoivent leur valeur par défaut. |
| `DATAT_ModifyRecord($id, $Changes, $OriginalKey = '')` | `Key` (la nouvelle). Seuls les champs fournis changent. |
| `DATAT_DeleteRecord($id, $KeyValues)` | – |
| `DATAT_Export($id)` | `Records` : clé interne => enregistrement |
| `DATAT_Import($id, $Records)` | `Added`, `Updated`, `Unchanged` |

`ModifyRecord()` trouve l’enregistrement grâce à `$OriginalKey`, la clé interne issue de
`Key`, ou, si ce paramètre est vide, grâce aux champs clés dans `$Changes`. Avec
`$OriginalKey`, les champs clés peuvent aussi être modifiés.

`Export()` renvoie toujours tous les enregistrements, indépendamment d’un filtre dans la
tuile. Les valeurs ont le type du champ ; les dates des champs String sont des chaînes
`YYYY-MM-DD`, la date et l’heure des champs Integer sont des horodatages Unix, les
nombres vides sont `null`.

`Import()` est une fusion atomique : les nouveaux enregistrements sont ajoutés, les
enregistrements existants ayant la même clé reçoivent les champs fournis, les
enregistrements identiques restent inchangés. Les enregistrements absents de
l’importation ne sont jamais supprimés. Si un enregistrement n’est pas valide, rien
n’est importé et `Message` indique lequel. Les `Records` de `DATAT_Export()` peuvent
être importés directement si les noms des champs correspondent.

Chaque modification apparaît immédiatement dans toutes les tuiles ouvertes.

| Statut | Signification |
|---:|---|
| 0 | OK |
| 1 | Configuration non valide |
| 2 | Champ clé manquant ou vide |
| 3 | Valeur non valide (type, plage ou option) |
| 4 | Enregistrement introuvable |
| 5 | La clé existe déjà |
| 6 | Champ inconnu |
| 7 | Champ obligatoire vide |
| 10 | Stockage des données verrouillé |
| 11 | Stockage des données illisible ou non inscriptible |
| 12 | Données d’importation non valides |
| 13 | Clé en double dans l’importation |

La variable Integer `DataRevision` sous l’instance augmente de un chaque fois que les
données stockées changent, que ce soit par la tuile, un script ou une modification de la
définition des champs. Un événement sur cette variable réagit à chaque modification.

## 8. Limites

Les enregistrements sont stockés sous forme d’un texte JSON dans un objet média masqué
sous l’instance, dans le fichier `media/DataTable_<InstanceID>_<MediaID>.json`. Chaque
enregistrement l’écrit entièrement, et la tuile reçoit toute la table (en plusieurs
parties, car Symcon limite un message de tuile à 1 Mo). Plusieurs milliers
d’enregistrements ne posent pas de problème ; la limite pratique dépend de la longueur
des enregistrements et de l’appareil qui affiche la tuile. DataTable ne remplace pas une
base de données.

**Objet média :** ne pas le supprimer, le déplacer ni le modifier à la main. S’il est
absent ou endommagé, l’instance affiche le statut 204 et refuse toute modification au
lieu de continuer avec une table vide. Une sauvegarde doit aussi contenir le répertoire
`media`.

**Mise à jour depuis le build 3 ou antérieur :** les enregistrements sont transférés
automatiquement dans l’objet média. En cas d’échec, ils restent inchangés dans
l’instance (statut 204), et la prochaine application de la configuration essaie à
nouveau. Un build antérieur n’affiche plus les données après la mise à jour ; faites donc
d’abord une sauvegarde.

**Copier une instance :** la copie reçoit son propre objet média avec son propre fichier
et contient tous les enregistrements de l’original. Ensuite, les deux instances sont
indépendantes l’une de l’autre.

**Supprimer une instance :** Symcon déplace le fichier contenant les enregistrements dans
le répertoire `deleted`.

## 9. Soutien

Ce module est gratuit. Pour soutenir l’auteur, vous pouvez faire un don via PayPal à
l’adresse ueli.schweizer@cassanis.fr

## 10. Historique des versions

**1.2 Build 6 :** Textes et documentation en français et en portugais du Brésil.

**1.2 Build 5 :** L’instance n’applique plus sa configuration de manière imbriquée
(`IPS_ApplyChanges` dans `ApplyChanges`), ce que les nouvelles versions de Symcon
refusent.

**1.2 Build 4 :** Les enregistrements sont désormais stockés dans un objet média et non
plus dans l’instance ; les enregistrements existants sont transférés automatiquement. Un
stockage illisible est signalé et n’est jamais écrasé. Faites une sauvegarde avant la mise
à jour (voir [Limites](#8-limites)).

**1.2 Build 3 :** Les champs Integer peuvent être affichés et modifiés comme date, heure
ou date et heure (horodatage Unix).

**1.2 Build 2 :** Première publication.
