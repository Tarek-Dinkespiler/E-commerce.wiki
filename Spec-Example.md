# SPEC - Design an administration space

SPEC Authors : Tarek  
SPEC Update : 20-01-2019  
 
### Introduction

Notre application a pour ambition de fournir une interface au commerçant afin qu'il puisse gérer son activité.  

### Définitions

Dans cette spec nous appellerons "espace public" la partie de l'application qui est accessible à tous les utilisateurs, y compris les pages privées des users.

Nous appellerons "espace administration" la partie de l'application qui n'est accessibles qu'aux admins.

### Besoins

1. Le rôle **Admin**  

L'enjeu principal de cette spec va être de faire en sorte que seuls les admins puissent accéder aux pages d'administration.  

2. Une interface administration différente de l'interface publique

Aussi, les pages d'administration devront être visuellement différentes du reste de l'application, de telle sorte que l'admin sâche immédiatement s'il est en train de visiter une page publique ou pas.  

### Solutions
 
1. Le rôle **Admin**

* Création du model Admin par l'intermédiaire de la gem Devise.
* Création du namespace "administration".
* Création du controller AdministrationController.  
  Ce controller aura la responsabilité de rediriger toutes les requêtes ne provenant pas d'un administrateur authentifié.

2. Une interface administration différente de l'interface publique

* Création du layout "administration".
* Création du fichier "administration.scss".
* Création des éléments de navigation bootstrap (navbar et sidebar) spécifiques à l'espace administration.
