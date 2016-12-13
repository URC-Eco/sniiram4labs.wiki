L'ajout d'un nouvel utilisateur RStudio se fait en créant un nouvel utilisateur Linux (tout utilisateur Linux non administrateur et avec un répertoire `home` sert de login RStudio). 

# Configuration

Avant de créer les utilisateurs il faut modifier la configuration de l'outil `adduser` pour ne pas que les fichiers des utilisateurs soient lus par d'autres personnes. En effet ces fichiers peuvent contenir des données et des codes d'accès spécifiques à des projets auxquels tous les utilisateurs n'ont pas accès.

**Oublier d'effectuer cette étape créé une vulnérabilité.**

[[Accéder au serveur]] par `ssh`.

Editer `/etc/adduser.conf` :

```sh
sudo nano /etc/adduser.conf
```

Interdire la lecture du dossier `home` des utilisateurs en modifiant l'option `DIR_MODE=0750` (voir [ce lien](https://www.digitalocean.com/community/tutorials/linux-permissions-basics-and-how-to-use-umask-on-a-vps#octal) pour une explication).

# Création

Il est maintenant possible de créer un utilisateur avec `adduser`, par exemple `alice` :

```sh
sudo adduser alice
```

Créer un mot de passe complexe : il est possible d'accéder à RStudio par le réseau avec ce login. Il est conseillé d'utiliser la [[fonction prédéfinie]] `genpass(10)`.

**Un mot de passe trop simple créé une vulnérabilité.**

Une fois connecté à `R` l'utilisateur pourra modifier son mot de passe avec la [[fonction prédéfinie]] `password()`.

Les autres informations à renseigner sont optionnelles.

# Sauvegarde

Si vous utilisez une [[sauvegarde externe]] des données des utilisateurs une étape supplémentaire est nécessaire. En effet comme les dossiers `home` des utilisateurs ne sont pas lisibles par d'autres utilisateurs, le programme de sauvegarde ne pourra pas y avoir accès. Pour qu'il puisse quand même lire ces dossiers il faut changer le groupe propriétaire avec l'outil `chown`.

Par exemple si l'utilisateur de la sauvegarde s'appelle `snapshot` et le nouvel utilisateur `alice` :

```sh
sudo chown :snapshot /home/alice/
```