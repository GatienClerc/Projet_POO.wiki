# Objectif:
1. créer des use case
2. créer des scénario
3. se renseigner sur MVC (Model Vue Controller), TK, customtk, un ORM le plus documenter (terminer a la maison si ce n'est pas fini) 

---
# Use cases:
## Admin  
<img alt="use cases Admin" src="https://github.com/user-attachments/assets/7aa93054-4f55-4bf3-9879-14e4ad47884c" />  
  
## Bibliothécaire  
<img alt="use cases Bibliothécaire" src="https://github.com/user-attachments/assets/308670f6-2320-4c72-919c-e4729173a8dd" />  


---
# scénario
| Scénario | Qui | Quoi | Comment|
| ----------- | ------------------ | -------------------------- | --------------------------------------------------------------------------------------- |
| N°1 | Thomas, bibliothécaire | Ajouter un nouveau livre | <p>1. Se connecter via Login.<p> 2. Ouvrir la fonctionnalité « Nouveau livre ».<p> 3. Saisir les informations du livre (titre, auteur, année, genre, code-barres).<p> 4. Vérifier que les champs obligatoires sont complets.<p> 5. Contrôler si le livre existe déjà dans la base.<p> 6. Confirmer l’ajout du livre.<p> 7. Publier le nouveau livre dans le système.
| N°2 | Sophie, bibliothécaire | Enregistrer l’emprunt d’un livre | <p>1. Se connecter via Login. <p>2. Accéder à « Emprunt livre ». <p>3. Rechercher le livre (titre, code-barres, auteur). <p>4. Sélectionner le livre dans les résultats affichés. <p>5. Vérifier si le livre est disponible ou déjà emprunté. <p>6. Saisir l’identifiant du lecteur. <p>7. Confirmer l’emprunt et enregistrer l’opération.
| N°3 | Lucas, bibliothécaire | Enregistrer le retour d’un livre emprunté | <p>1. Se connecter via Login. <p>2. Ouvrir la fonctionnalité « Retour livres ». <p>3. Scanner ou saisir le code-barres du livre retourné. <p>4. Afficher les informations de l’emprunt associé. <p>5. Vérifier que le livre correspond à l’emprunt en cours. <p>6. Confirmer la restitution du livre. <p>7. Mettre à jour l’état du livre en disponible.
| N°4 | Emma, bibliothécaire | Ajouter un nouveau client dans le système | <p>1. Se connecter via Login. <p>2. Cliquer sur « Nouveau client ». <p>3. Ouvrir le formulaire pour entrer les informations du client (nom, prénom, adresse, contact). <p>4. Vérifier que tous les champs obligatoires sont remplis. <p>5. Contrôler que le client n’existe pas déjà dans la base. <p>6. Confirmer l’ajout du client. <p>7. Enregistrer le nouveau client et afficher un message de confirmation.
| N°5 | Nadia, bibliothécaire | Afficher la liste complète des livres | <p>1. Se connecter via Login. <p>2. Cliquer sur « Liste des livres ». <p>3. Charger tous les livres présents dans la base. <p>4. Afficher les livres sous forme de tableau ou liste. <p>5. Vérifier les infos principales (titre, auteur, disponibilité). <p>6. Naviguer dans la liste ou utiliser les filtres. <p>7. Sélectionner un livre pour voir sa fiche.
| N°6 | Julie, bibliothécaire | Chercher un livre précis parmi la base | <p>1. Se connecter via Login. <p>2. Aller dans « Liste des livres » ou accéder au champ de recherche. <p>3. Saisir un mot-clé : titre, auteur ou code-barres. <p>4. Lancer la recherche. <p>5. Afficher les résultats correspondants. <p>6. Vérifier que le livre recherché apparaît. <p>7. Sélectionner un résultat pour voir les détails du livre.
| N°7 | Clara, bibliothécaire | Consulter les informations détaillées d’un livre sélectionné | <p>1. Se connecter via Login. <p>2. Ouvrir « Liste des livres ». <p>3. Choisir un livre dans la liste affichée. <p>4. Cliquer sur « afficher + ». <p>5. Ouvrir la fiche détaillée du livre (titre, auteur, état, description). <p>6. Vérifier la disponibilité actuelle du livre. <p>7. Revenir à la liste ou fermer la fiche.
| N°8 | Alex, bibliothécaire | Consulter la fiche d’un livre après une recherche | <p>1. Se connecter via Login. <p>2. Accéder au champ de recherche de livre. <p>3. Entrer un mot-clé (titre, auteur, code-barres). <p>4. Lancer la recherche et afficher les résultats. <p>5. Sélectionner le livre trouvé. <p>6. Ouvrir la fiche complète du livre. <p>7. Lire les informations détaillées et vérifier l’état du livre.
| N°9 | Martin, administrateur | Ajouter un nouveau bibliothécaire dans le système | <p>1. Se connecter via Login en tant qu’administrateur. <p>2. Cliquer sur « Nouveau bibliothécaire ». <p>3. Ouvrir le formulaire d’ajout du bibliothécaire. <p>4. Saisir les informations nécessaires (nom, prénom, identifiant, mot de passe). <p>5. Vérifier que tous les champs requis sont remplis. <p>6. Contrôler que le bibliothécaire n’existe pas déjà dans la base. <p>7. Confirmer l’ajout et enregistrer le nouveau bibliothécaire dans le système.

