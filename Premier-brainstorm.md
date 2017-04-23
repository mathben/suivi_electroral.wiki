# Analyse des besoins
Qui: un conseiller.ère municipal ou maire.resse

Quoi: Accès à un logiciel via mobile, avec formulaire et base de donnée

Pourquoi: Faire du porte à porte, partage de donnée et multi-utilisateur

Solution précédante: formulaire sur Microsoft Access

Besoin: plusieurs vues, plusieurs modèles, des restrictions d'accès à l'information et une facilité de ceuillette d'information

# Rôle
* Citoyen (externe), permet de voir que les informations qui lui sont associés et qu'on veut lui montrer
* Utilisateur (conseiller.ère municipal ou maire.resse), permet de voir les informations du citoyen et les notes, à les droits d'écriture
* Admin, permet de faire l'administration du logiciel

# Info
(caché)
* date update historique
* mention visite par mandat électorale
* remise de carte d'affaire
* mention invitation d'événement
* Affichage sécurité
* Opinion des citoyens avec questionnaire
* carte noël, gratuité eau
* mention maison à vendre/vendu (année d'arrivé)
* mentionner lorsqu'il faut visiter ou erreur sur champs (courriel)
* support ancien propriétaire (déménagement)
* plainte + demande du citoyen
* affiche de vitesse

# Pointage
Pour période électorale
* Si voté et quand
* pour ou contre
* si reçu affiche (autorisé)
* vote par anticipation

# Vue des pages
## Vue carte
* Id
* Rue/adresse
* bouton imprimer
* bouton suivant/précédant

## Vue sondage
* question + date

## Vue élection
* bouton impression
* carte électoral adapté pour conseiller
  * + info/personne
  * note personnel (à la demande)
  * mettre toute info

## Vue téléphoniste
* secteur, séquence
* besoin de transport
* quand on a appelé?
* ne plus appeler (bool), dit à voté, besoin de transport
* commentaire du téléphoniste

## Vue enveloppe
* info à mettre sur enveloppe
* template impression d'enveloppe

## Vue index
* Recherche par rue, par adresse et par nom.

# Fonctionnalité
## Migration
* export en csv du Access
* import et mentionner erreur par entré
* connection manuelle des données

## Serveur
* Porte à porte - owner et sync après
* multi écrite/lecture pour téléphoniste

## Restriction
Pour porte en porte
* Nom en majuscule
* adresse en majuscule

# Analyse des données - statistique
nb de : 
* courriel
* carte noël donnée par année
* maison à visité (visité par mandat)
* carte d'affaire donnée par année
* demande, infrastructure citoyen par année
* pour/contre/indécis + total de vote
* tranche d'heure par nombre de vote
* sondage (sondé) par année
* gens ayant besoin de transport pour voter (téléphoniste)
* gens à ne plus appeler
* appel effectué