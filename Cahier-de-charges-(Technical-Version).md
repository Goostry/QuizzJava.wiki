<h2>Cahier de charges (Technical Version)</h2>

<div>
<p>Cette application est composée de 3 pages principales: </p>
<ul>
    <li>Une page d'introduction, où le joueur peut se connecter</li>
    <li>Une page de choix, où le joueur peut choisir le sujet sur lequel il sera interrogé, il peut voir ses points et son niveau dans chaque catégorie et il peut, s'il le désire, proposer une question qui pourra être ajoutée dans une des catégories</li>
    <li>Une page de questions, où le joueur est interrogé et où il peut gagner des points</li>
</ul>
</div>
<div>
<h3>Page d'introduction</h3>
<p>Cette page est composée de 2 boutons, un pour créer un compte et un autre pour se connecter si le compte n'existe pas, de 2 champs de textes qui permettent d'écrire un pseudo unique et un prénom !</p>
<p>Lorsque l'on clique sur le bouton pour s'enregistrer, le programme va se connecter à la base de données et vérifier si le pseudo n'existe pas déjà dans la base de données. S'il n'est pas dedans, l'ajoute à celle-ci et envoie le joueur à la page de choix de sujet. Si le pseudo est dans la BDD, le programme va dire que ce pseudo existe déjà, le joueur peut soit essayer de se connecter avec ce même pseudo, soit le changer!</p>
<p>Lorsque l'on clique sur le bouton pour se connecter, le programme va se connecter à la BDD et vérifier si le pseudo et le prénom sont bien présent dans la BDD et s'ils se combinent. S'il ne sont pas bons, le programme affiche que le pseudo ou le prénom n'est pas bon. S'ils sont juste, le programme envoie le joueur à la page de choix de sujet.</p>
</div>
<div>
<h3>Page de choix de sujet</h3>
<p>Cette page est composée de plusieurs champs, un avec les infos sur le joueur, un autre avec un bouton pour proposer une question à ajouter dans la BDD et un champ de choix de sujet sur lequel le joueur sera interrogé !</p>
<p>Les informations sur le joueur sont son prénom, le nombre de points qu'il a gagné en répondant aux questions et le niveau qu'il a débloqué dans chaque sujet, par défaut le joueur est au niveau 1 dans chaque sujet ! </p>
<p>Lorsque l'on clique sur le bouton pour proposer une question, un formulaire composé de 5 champs textes s'affiche et le joueur peut proposer sa question en indiquant la bonne réponse en première réponse. Il y a deux boutons en dessous de ce formulaire, un pour valider et envoyer la question proposée dans la BDD et un autre pour retourner au menu de choix de sujet !</p>
<p>La partie de choix de sujet est composée d'une liste déroulante pour choisir le sujet sur lequel le joueur sera interrogé, une fois ce sujet choisi, 3 boutons apparaissent pour choisir le niveau des questions dans le sujet.
Si le joueurs veut débloquer le niveau 2, il devra dépenser 200 points pour pouvoir l'avoir et 400 points pour le niveau 3 ! Une fois qu'il a cliqué sur l'un de ces boutons, il est directement envoyé dans la page de questions.</p>
</div>
<div>
<h3>Page de questions</h3>
<p>Dans cette page, les questions sont choisies aléatoirement dans la base de données en fonction du sujet et du niveau de celle-ci. Les réponses sont quand à elles aussi mélangées et sont représentées dans des boutons. Le programme va poser 3 questions et affichera a chaque fois que le joueur aura répondu si celui-ci a juste ou non ! Une fois que le joueurs aura répondu à ces 3 questions, il est renvoyé à la pag de choix de sujet et ses points auront évolués.</p>
</div>