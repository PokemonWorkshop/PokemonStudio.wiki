*(This page will be translated later.)*

Cette page liste les cas de tests à réaliser pour valider la non régression des fonctionnalités liées à la page des Quêtes de la Base de Données sur Pokémon Studio.
## Fonctionnalités à tester
- [ ] Rechercher une quête
- [ ] Gérer le nom de la quête
- [ ] Gérer la catégorie de la quête
- [ ] Gérer la description de la quête
- [ ] Ajouter un objectif
- [ ] Importer des objectifs
- [ ] Éditer un objectif
- [ ] Supprimer un objectif
- [ ] Supprimer tous les objectifs
- [ ] Ordonner la liste des objectifs
- [ ] Ajouter une récompense
- [ ] Importer des récompenses
- [ ] Éditer une récompense
- [ ] Supprimer une récompense
- [ ] Supprimer toutes les récompenses
- [ ] Ajout d'une quête
- [ ] Supprimer une quête
## Rechercher une quête
* ETANT DONNE QUE je souhaite rechercher une quête dans la liste déroulante principale
* QUAND je saisi du texte
	* ET que je recherche une quête par son identifiant unique "quest_X"
	* OU que je recherche une quête par son nom
* ALORS la liste affiche le contenu correspondant à ma recherche
## Bloc Informations générales
### Gérer le nom de la quête
- ETANT DONNÉ QUE je souhaite donner un nom à une quête
- QUAND je clique sur le bloc des informations générales
- ET que je modifie le nom de la quête
- ET que je clique en dehors de la modale d'édition pour valider la modification
- ALORS le nom de la quête a bien été modifié
### Gérer la catégorie de la quête
- ETANT DONNÉ QUE je souhaite gérer la catégorise d'une quête
- QUAND je clique sur le bloc des informations générales
- ET que je modifie la catégorie de la quête en utilisant la liste déroulante
- ET que je clique en dehors de la modale d'édition pour valider la modification
- ALORS la catégorie de la quête a bien été modifiée
### Gérer la description de la quête
- ETANT DONNÉ QUE je souhaite donner une description à une quête
- QUAND je clique sur le bloc des informations générales
- ET que je modifie la description de la quête
- ET que je clique en dehors de la modale d'édition pour valider la modification
- ALORS la description de la quête a bien été modifiée
## Bloc Objectifs
### Ajouter un objectif
* ÉTANT DONNÉ QUE je souhaite ajouter un nouvel objectif à une quête
* QUAND je clique sur le bouton "Ajouter un objectif" dans le bloc "Objectifs" de la page
* ET que je sélectionne le type d'objectif
* ET que je renseigne les champs du formulaire
* ET que je valide le formulaire en cliquant sur "Ajouter un objectif"
* ALORS l'objectif est bien ajouté à la quête
### Éditer un objectif
* ÉTANT DONNÉ QUE je souhaite modifier un objectif d'une quête
* QUAND je clique sur le bouton bleu avec l'icône de crayon
* ET que je modifie le type de l'objectif
* ET que je rempli les nouvelles informations nécessaires
- ET que je clique en dehors de la modale d'édition pour valider la modification
* ALORS l'objectif a bien été modifié
### Importer des objectifs
* ÉTANT DONNÉ QUE je souhaite importer les objectifs d'une autre quête
* QUAND je clique sur le bouton "Importer des objectifs" dans le bloc "Objectifs" de la page
* ET que je sélectionne une quête dans la liste déroulante "Importer les objectifs de"
* ET que j'active le toggle "Remplacer les objectifs" (facultatif)
* ET que je valide le formulaire en cliquant sur "Importer"
* ALORS les objectifs sont bien importés comme attendu
### Supprimer un objectif
* ÉTANT DONNÉ QUE je souhaite supprimer un objectif d'une quête
* QUAND je clique sur le bouton rouge avec l'icône de poubelle dans le bloc "Objectifs" de la page
* ALORS l'objectif est bien supprimé
### Supprimer tous les objectifs
* ÉTANT DONNÉ QUE je souhaite supprimer tous les objectifs d'une quête
* QUAND je clique sur le bouton "Tout supprimer" dans le bloc "Objectifs" de la page
* ET que je valide en cliquant sur le bouton rouge "Supprimer"
* ALORS les objectifs sont bien supprimés
### Ordonner la liste des objectifs
* ÉTANT DONNÉ QUE je souhaite réordonner la liste des objectifs d'une quête
* QUAND je sélectionne un objectif avec un clique gauche sur l'icône de déplacement "="
* ET que je déplace un objectif pour le replacer dans la liste en maintenant le clique gauche enfoncé
* ET que je relâche le clique gauche
* ALORS les objectifs sont bien réorganisés dans l'ordre souhaité
## Bloc Récompenses
### Ajouter une récompense
* ÉTANT DONNÉ QUE je souhaite ajouter une nouvelle récompense à une quête
* QUAND je clique sur le bouton "Ajouter une récompense" dans le bloc "Récompenses" de la page
* ET que je sélectionne le type de récompense
* ET que je renseigne les champs du formulaire
* ET que je valide le formulaire en cliquant sur "Ajouter une récompense"
* ALORS la récompense est bien ajoutée à la quête
### Éditer une récompense
* ÉTANT DONNÉ QUE je souhaite modifier une récompense d'une quête
* QUAND je clique sur le bouton bleu avec l'icône de crayon
* ET que je modifie le type de la récompense
* ET que je rempli les nouvelles informations nécessaires
- ET que je clique en dehors de la modale d'édition pour valider la modification
* ALORS la récompense a bien été modifiée
### Importer des récompenses
* ÉTANT DONNÉ QUE je souhaite importer les récompenses d'une autre quête
* QUAND je clique sur le bouton "Importer des récompenses" dans le bloc "Récompenses" de la page
* ET que je sélectionne une quête dans la liste déroulante "Importer les récompenses de"
* ET que j'active le toggle "Remplacer les récompenses" (facultatif)
* ET que je valide le formulaire en cliquant sur "Importer"
* ALORS les récompenses sont bien importées comme attendu
### Supprimer une récompense
* ÉTANT DONNÉ QUE je souhaite une récompense d'une quête
* QUAND je clique sur le bouton rouge avec l'icône de poubelle dans le bloc "Récompenses" de la page
* ALORS la récompense est bien supprimée
### Supprimer toutes les récompenses
* ÉTANT DONNÉ QUE je souhaite supprimer tous les récompenses d'une quête
* QUAND je clique sur le bouton "Tout supprimer" dans le bloc "Récompenses" de la page
* ET que je valide en cliquant sur le bouton rouge "Supprimer"
* ALORS les récompenses sont bien supprimées
### Ajout d'une quête
* ETANT DONNE QUE je souhaite créer une nouvelle quête
* QUAND je clique sur le bouton bleu "Nouvelle quête" en haut de la page
* ET que je donne un nom à la quête
* ET que je choisi la catégorie de la quête (facultatif)
* ET que je donne une description à la quête (facultatif)
* ET que je valide le formulaire en cliquant sur "Ajouter la quête"
* ALORS la quête est créée avec les informations que j'ai donné
### Suppression d'une quête
* ETANT DONNE QUE je souhaite supprimer une quête
* QUAND je clique sur le bouton rouge "Supprimer cette quête" dans le bloc "Suppression" de la page
* ET que je valide en cliquant sur le bouton rouge "Supprimer"
* ALORS la quête est supprimée de la liste