
# Nouveauté :
 ## Création d'une issue sur github via Trello:

Il y a maintenant la possibilité de créer directement via trello son ticket sur github, je detail: 
* Sur Trello lorsque je met mon ticket dans la colone "En cours" une issue est créé sur github
![image](https://user-images.githubusercontent.com/55503103/208205768-558ff660-de90-4174-bca1-6fe0e837e137.png)
* L'issue aura toute les infos concernant le ticket pris sur Trello, a savoir le nom de la branche son numéro, ses taches etc..
* Je peux donc créer ma branche directement via cette issue
![image](https://user-images.githubusercontent.com/55503103/208207994-48f39608-7b1e-44cf-ad25-dbf1ee77019c.png)
* laisser tel quel ensuite, a la limite vérifier en cliquant sur **change branch source** pour voir si master est bien sélectionné mais ca devrait être le cas par default.
* une pop-up apparait et copier coller les commandes dans le terminal eclipse ou vscode  

***

# Création d'un ticket :
* Numéro du ticket-description-de-la-fonctionnalité  ex: 1-creation-entity-user
* Description du ticket si besoin
* Découper le ticket en plusieurs tache si besoin (plus facile pour dev et pour review les PR)


***


# Création de la branche :
* Créer sa branche en partant de master (prod), se placer sur master et taper :
 - `git checkout master` pour se placer sur master
 - `git pull` pour mettre a jour master et récupérer les dernières modif
 - git checkout -b suivis du numéro-nom-du-ticket
 ----> ex: `git checkout -b 1-creation-entity-user`
* une fois le dev effectuer si aucun commit sur sa branche n'a encore été fait :
> - `git add .`
> - `git commit -m"nom de la branche, description du dev"`
> - `git push -u origin` suivie du nom de la branche: 1-creation-entity-user

* Si un ou des précédents commits ont été effectué il faut les squash: 
> - `git rebase -i HEAD~n`       ------> n= numero de commit a remonter
> - ensuite une pop-up s'affiche, appuyer sur `i` (pour insert) laisser le premier commit en pick et tout les autres les changer en `s` (pour squash)
> - `:wq`  pour (write and quit) pour quitter la popup
> - une seconde popup s'ouvre meme manip , `i` puis mettre des `#` devant les commentaire que l'on ne souhaite pas pour n'en laisser qu'un (**Obligatoire**), :wq
> - le squash finis il faut impérativement finir avec un `git push -f `