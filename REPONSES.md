# Questions de réflexion — Droits Linux

- **Quels droits s’appliquent à Bob ?** Vérifier avec `ls -l` qui possède le fichier et à quel groupe il appartient. Si Bob est propriétaire, on lit les droits du propriétaire. Sinon, `id bob` indique si les droits du groupe s’appliquent. Dans les autres cas, on lit les droits « autres ».
- **Quel droit permet d’entrer dans un dossier ?** Le droit `x` autorise la traversée. On l’accorde à la catégorie concernée sur le dossier et ses parents. Le droit `r` permet de lister ses entrées.
- **Pourquoi passwd utilise-t-il SUID ?** Sur un système où `/usr/bin/passwd` appartient à root et porte ce bit, la commande s’exécute avec l’identité effective de root pour mettre à jour le fichier protégé des mots de passe. Le programme contrôle quel compte l’utilisateur peut modifier.
