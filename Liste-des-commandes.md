# Liste des commandes

**SET** : sauvegarde la valeur avec la clé   
``$ set <cle> <valeur> ``

**GET** : récupère la valeur sauvegardee avec la clé <cle>  
``$ get <cle> ``

**INCREMENT** : incrémente d'une valeur donnée celle sauvegardée avec la clé. Incrémente de 1 si seule la clé est en paramètre   
``$  increment <cle>``  
``$  increment <cle> <valeur> ``  

**LIST_ADD** : ajoute une valeur à la liste sauvegardée avec la clé. Créé une liste à la clé si elle n'existe pas déjà  
``$ list_add <cle> <valeur> ``

**GETATINDEX** : récupére l'élèment sauvegardé à l'indice dans la liste clé  
``$ getAtIndex <cle> <indice> ``

**LIST_REMOVE** : supprime l'élèment à l'indice dans la liste clé  
``$ list_remove <cle> <indice> ``

**REMOVE** : supprime la donnée sauvegardée avec la clé  et la clé elle même  
``$ remove <cle> ``

		