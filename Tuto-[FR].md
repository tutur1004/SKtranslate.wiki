## Comment utiliser $Ktranslate

### Commandes:
```yml
/lang [<lang name>]
Desc: définir votre langue
Perms: pas de permission, tous les joueurs peuvent l'utiliser !

/lang reload
Desc: reload des configs, il n'est pas nécéssaire de reload pour vos chagements de traduction, il faut seulement reload quand vous avez ajouté une nouvelle langue ou modifié la langue par défaut
Perms: sktranslate.lang-reload
```

### Utilisation dans Skript:
$Ktranslate peut être utilisé dans tous les effects `(send|message)`.
Vous avez juste besoin de mettre `%translate(player's uuid, ""mettre-ici-l'index-de-traduction"")%`
```yml
#Exemple
send "%translate(player's uuid, ""exemple-message1"")%" to player
```
Le Skript ci-dessus permet d'envoyer `exemple-message1` dans la langue du joueur!

### Définir des traductions dans translate.yml
Si vous voulez ajouter un message qui dit `Mutation effectuée`, exemple pour un Skript nommé `hero`.
dans le fichier translate.yml vous devez juste ajouter:
```yml
français:
    #ajout:
    hero-mutation-done: "Mutation effectuée"

english:
    #ajout:
    hero-mutation-done: "Mutation is done"
```

### Ajouter de nouvelles langues dans translate.yml
Probablement la partie la plus simple de cet addon.
Mais soyez sûr que c'est la partie la plus longue à faire x)
```yml
#Commencez par ajouter votre langue dans la lang list:
lang-list:
- français
- english
- votrenouvellelangue

#Et après ajoutez la langue dans la section des langues:

français:
    #Les traductions

english:
    #Les traductions

votrenouvellelangue:
    #Les traductions
```
Avant de reload les configs, Assurez-vous que toutes les traductions dans `votrenouvellelangue:` sont bien définies !!! c'est très important !!!

Bien sûr, vous pourrez modifier les traductions après sans besoin de reload !