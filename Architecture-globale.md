Description de l'organisation fonctionnelle et physique.

Trois entités : utilisateur, RStudio, base SQL. Schéma des 3. Les données sont sur la base. Seul RStudio peut avoir accès à la base. Les utilisateur accèdent à RStudio depuis leur poste. Il est possible pour les utilisateurs de travailler sur R sur RStudio.

Physiquement la base SQL et RStudio sont sur un serveur. Les utilisateurs se connectent à distance par leur navigateur. Les extractions sont effectuées par le moteur SQL, optimisé pour les grandes bases de données. Le code R exécuté par les utilisateurs tourne sur le serveur, aucun calculé n'est effectué sur le poste des utilisateurs.