## Documentation POC BSSAF

Le chemin du POC sous Cerise est :
/var/data/nfs/CERISE/01-Espace-de-Partage/Partage-de-code/ExemplesDeCode/chaine_post_collecte

Le dépôt distant du POC est disponible ici : 
https://forge.agriculture.rie.gouv.fr/gitlab/ssp/bssef/esea_chaine_post_collecte

## Contexte

Travail collectif à 5 personnes sur 2 bureaux différents (BSSAF et BMS)

**Proposition d’organisation**  

Les dépôts locaux et distants contiennent 6 branches (1 branche principale + 1 branche par développeur).

Lorsqu’un des agent/développeur veut travailler sur le projet, il doit (résumé - voir + de détails en dessous de cette page) :

1.	Ouvrir le projet R (****.Rproj****)
2.	Par sécurité, se positionner sur la branche ****master**** (rappel sur comment faire : https://ssm-agriculture.github.io/formation-git/#/changer-de-branche)
3.	Faire un ****git pull**** avec le bouton de RStudio pour récupérer le travail que les autres développeurs ont fusionné sur la branche ****master****
4.	Se positionner sur sa branche de travail personnelle, par exemple ****eric****
5.	Mettre à jour la branche ****eric**** avec les dernières modifications poussées sur ****master****
6.	Effectuer les modifications sur sa branche.
Par exemple, ici on a modifié le contenu du programme R ****02_Traitements_identifiant/Exemple.R****
7.	Ajouter les modifications à l’index (en cochant la case devant le nom des fichiers) puis effectuer un commit (en renseignant le message de commit puis en appuyant sur le bouton « Commit » de RStudio)
8.	Pousser les modifications sur la forge Gitlab en cliquant sur le bouton de RStudio « ****Push**** ».
Éric pousse ainsi sa branche locale eric sur la branche distante eric 😄)
9.	Sur la forge Gitlab, Éric fait une demande de ****merge requests**** pour fusionner ses modifications dans la branche principale master.
10.	Une fois la fusion effectuée, Éric retourne sous Cerise et se positionne sur la branche ****master****.
11.	Puis effectuer un « ****git pull**** » pour récupérer les modifications fusionnées sur master (en cliquant sur le bouton « ****Pull**** » de RStudio.
Vous devriez voir apparaître dans les programmes R, les modifications que vous avez poussées sur la branche de travail eric.
12.	Éric peut fermer le projet.

**Détails avec illustrations des différentes étapes :**

1.	Ouvrir le projet R (.Rproj)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/50299062-4dd6-4881-8857-ee099781e798)

 
2.	Par sécurité, se positionner sur la branche master (rappel sur comment faire : https://ssm-agriculture.github.io/formation-git/#/changer-de-branche)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/ea43da90-2b90-4f15-9bf9-01bd5c9df243)

3.	Faire un git pull avec le bouton de RStudio pour récupérer le travail que les autres développeurs ont fusionné sur la branche master

Si vos collègues ont bien travaillé, vous devriez avoir ce message apparaître (sinon ce n'est pas grave, vous avez bien fait de suivre cette étape):  
 
![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/5dff3439-ce6c-4b26-a448-820fdc497ec5)


4.	Se positionner sur sa branche de travail personnelle, par exemple eric

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/616dff15-2a6b-432e-8412-4ddb03948d01)

5.	Mettre à jour la branche eric avec les dernières modifications poussées sur master (obligatoirement avec le terminal ici)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/6614c1d3-3bed-43b3-b215-99dd87b86a58)

6.	Effectuer les modifications sur sa branche.
Par exemple, ici on a modifié le contenu du programme R 02_Traitements_identifiant/Exemple.R

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/e481b6d6-ef46-4a37-80af-060f9dbc9cb4)

7.	Ajouter les modifications à l’index (en cochant la case devant le nom des fichiers) puis effectuer un commit (en renseignant le message de commit puis en appuyant sur le bouton « Commit » de RStudio)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/4f80e626-7256-4d2c-9767-b60420952a52)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/31f2213d-82f0-47d7-afe3-883304246228)

8.	Pousser les modifications sur la forge Gitlab en cliquant sur le bouton de RStudio « Push ».
Éric pousse ainsi sa branche locale eric sur la branche distante eric 😄)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/8e8e2030-d8de-4a70-b510-53d20be17d13)

9.	Sur la forge Gitlab, Éric fait une demande de merge requests pour fusionner ses modifications dans la branche principale master.

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/0338bd95-ba6f-4617-9e4e-8d7cfbec46d5)

Renseigner la page relative à la merge request (au minimum lui donner un titre) + d'infos sur comment remplir cette page [sur cette slide](https://ssm-agriculture.github.io/formation-git/#/fusionner-deux-branches-avec-gitlab-23)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/bda84bc7-8a22-4d5d-bfe1-f605e1b3efd2)

Puis effectuer la fusion en cliquant sur le bouton « Create merge request »
Dans notre organisation, laisser décocher la case « Delete source branch when merge request is accepted » parce que la branche eric est une branche permanente (voir [cette slide](https://ssm-agriculture.github.io/formation-git/#/organisation-au-demesis) issue de la formation)

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/64963b3d-2d3e-471f-afd2-9d70d72d4768)

Après vérification par Git qu’il n’y a pas de conflit, cliquez sur le bouton « Merge » de Gitlab

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/8a23553c-666d-4d9d-b65d-106f1f13b3da)

10.	Une fois la fusion effectuée, Éric retourne sous Cerise et se positionne sur la branche master.

![image](https://github.com/SSM-Agriculture/formation-git/assets/13397519/6a1a38df-6f08-4c62-bbe9-abbba13149a4)

11.	Puis effectuer un « git pull » pour récupérer les modifications fusionnées sur master (en cliquant sur le bouton « Pull » de RStudio.
Vous devriez voir apparaître dans les programmes R, les modifications que vous avez poussées sur la branche de travail eric.

12.	Éric peut fermer le projet.













