L'ajout d'un nouvel utilisateur RStudio se fait en créant un nouvel utilisateur Linux^[Tout utilisateur Linux non sudo sert de login RStudio]. 

Avant de créer les utilisateurs il faut modifier la configuration de l'outil `adduser` pour ne pas que les fichiers des utilisateurs soient lus par d'autres personnes. En effet ces fichiers peuvent contenir des données et des codes d'accès spécifiques à des projets auxquels tous les utilisateurs n'ont pas accès.

[|Accéder au serveur] par `ssh`.

Editer `/etc/adduser.conf` :

```sh
sudo nano /etc/adduser.conf
```

Interdire la lecture du fichier `home` des utilisateurs en modifiant l'option `DIR_MODE=0750` (voir [ce lien](https://www.digitalocean.com/community/tutorials/linux-permissions-basics-and-how-to-use-umask-on-a-vps#octal) pour une explication).

Il est maintenant possible de créer un utilisateur avec `adduser`, par exemple `alice` :

```sh
sudo adduser alice
```

Créer un mot de passe complexe : il est possible d'accéder à RStudio par le réseau avec ce login. Une fois connecté à `R` l'utilisateur pourra modifier son mot de passe avec la [|fonction prédéfinie] `password()`.

Les autres informations à renseigner sont optionnelles.