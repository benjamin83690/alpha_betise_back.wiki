# Création d'un ticket :
* Numéro du ticket-description-de-la-fonctionnalité  ex: 1-creation-entity-user
* Description du ticket si besoin
* Découper le ticket en plusieurs tache si besoin (plus facile pour dev et pour review les PR)

# Création de la branche :
* Créer sa branche en partant de master (prod), se placer sur master et taper :
 - `git checkout master` pour se placer sur master
 - `git pull` pour mettre a jour master et récupérer les dernières modif
 - git checkout -b suivis du numéro-nom-du-ticket
 ----> ex: `git checkout -b 1-creation-entity-user`
* une fois le dev effectuer si aucun commit sur sa branche n'a encore été fait :
> - `git add .`
> - `git commit -m"description du dev , ex: 1-creation-entity-user"`
> - `git push -u origin` suivie du nom de la branche: 1-creation-entity-user

* Si un ou des précédents commits ont été effectué il faut les squash: 
> - `git rebase -i HEAD~n`       ------> n= numero de commit a remonter
> - ensuite une pop-up s'affiche, appuyer sur `i` (pour insert) laisser le premier commit en pick et tout les autres les changer en `s` (pour squash)
> - `:wq`  pour (write and quit) pour quitter la popup
> - une seconde popup s'ouvre meme manip , `i` puis mettre des `#` devant les commentaire que l'on ne souhaite pas pour n'en laisser qu'un (**Obligatoire**), :wq
> - le squash finis il faut impérativement finir avec un `git push -f `