**SET** : sauvegarde la valeur <valeur> avec la cle <cle>   
``$ set <cle> <valeur> ``

**GET** : récupère la valeur sauvegardee avec la cle <cle>
``$ get <cle> ``

**INCREMENT** : incremente de <valeur> la valeur sauvegardee avec la cle <cle> 
``$  increment <cle> <valeur> ``

**LIST_ADD** : ajoute <valeur> a la liste sauvegardee avec <cle>. Cree une liste a cle si elle n'existe pas deja
``$ list_add <cle> <valeur> ``

**GETATINDEX** : recupere l'element sauvegarde a l'<indice> dans la liste <cle>
``$ getAtIndex <cle> <indice> ``

**LIST_REMOVE** : supprime l'element a l'<indice> dans la liste <cle>
``$ list_remove <cle> <indice> ``

**REMOVE** : supprime la donnee sauvegardee avec <cle> et <cle> elle meme
``$ remove <cle> ``

		