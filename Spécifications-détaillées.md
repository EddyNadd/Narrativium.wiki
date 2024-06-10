# Développement d'un éditeur d'histoire dont on est le héros

Nous allons développer notre application en utilisant le framework C++ Qt, qui comprendra les fonctionnalités suivantes séparées en édition/lecture:

### Écriture d'histoires dont on est le héros

![ui](uploads/08ac5b3438ed8c48f82b579b852315be/mq01.jpg){width="25%" height="25%"}

* Création d'une page titre pour l'histoire.

  ![title](uploads/c9784f6c53940cb8ac54f9df012095c8/mq02.jpg){width="25%" height="25%"}
* Ajout, modification, suppression de nœud et de leurs liens.

  ![editor](uploads/9be64df9f76259e4fc5aee72c16c5ba0/mq03.jpg){width="25%" height="25%"}
* Interface graphique intuitive sur un modèle de nœuds, plusieurs types à choix:
  * Nœuds de départ: unique lien sortant (tous les autres types de nœuds peuvent avoir plusieurs liens en entrée).
  * Nœuds narratifs: texte et lien sur un seul autre nœud.

    ![narra](uploads/8741f7887fb40bc075f7442c6417e104/mq04.jpg){width="25%" height="25%"}
  * Nœuds à choix multiples: texte et liste de choix avec un lien par choix.

    ![multi](uploads/fb33d6836d6e2dc73988ea710f7610ed/mq06.jpg){width="25%" height="25%"}
  * Nœuds narratifs conditionnels: texte et liens sur plusieurs nœuds en spécifiant les conditions à remplir.

    ![cond](uploads/31293db08b7ef615b5ad91cb313eca02/mq05.jpg){width="25%" height="25%"}
  * Nœuds à choix multiples conditionnels: texte, liste de choix et liens sur plusieurs nœuds en spécifiant les conditions à remplir.

    ![multicond](/isc/2023-24/niveau-2/2282.1-projet-p2-sp-il/groupe-4-narrativium/-/wikis/uploads/b469f354aaad8316daa832c85fedb7d2/mq07.jpg){width="25%" height="25%"}
  * Nœuds conséquence modifiant la valeur d'une variable utilisées dans les conditions, avec un seul lien sortant.
  * Nœuds minuteurs: texte, timer, lien vers un nœud.
  * Nœuds de fin: texte.
* Sauvegarde d'histoire en sérialisant dans un fichier.
* Possibilité de reprendre un fichier sauvegardé pour l'éditer.

  ![open](uploads/c742bf1fd5f23531cad3e593efc50c98/mq08.jpg){width="25%" height="25%"}
* Possibilité d'ajouter des images dans les nœuds (de tout types).
  * Utilisation d'IA pour la génération automatique de texte/images.

### Lecture d'histoires dont on est le héros

* Chargement d'histoire en désérialisant un fichier.

  ![load](uploads/551e69981f5510191c793c1b3699952f/mq09.jpg){width="25%" height="25%"}
* Interface différente permettant de "jouer" une histoire dont on est le héros publiée.
  * Présentation du texte avec différents boutton (simplement "continuer" dans le cas d'un nœud narratif). Chaque affichage correspondrait à un nœud dans l'histoire.

    ![play](uploads/cb8a6d8358445394d603aff31a3bbf96/mq10.jpg){width="25%" height="25%"}
* Notifications lors de la fin des minuteurs.
* Reprise d'une histoire en cours (avec sauvegarde de la progression).