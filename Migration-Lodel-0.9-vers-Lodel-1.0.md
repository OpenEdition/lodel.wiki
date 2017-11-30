Attention, la migration est une procédure délicate, qui peut demander rigueur et patience, selon vos données et votre config...

Pour la mise à jour de 0.9 en 1.0, après avoir mis à jour le code de Lodel, copier le fichier lodel/install/upgrade/1.0.0.php à la racine du site et accéder à ce fichier par le navigateur : http://mondomaine.com/monsite/1.0.0.php, suivre les instructions et vérifier que les requêtes ne sont pas erronées, puis valider l'exécution des requêtes en bas de page.

Une fois cette étape réalisée, il faut supprimer le fichier 1.0.0.php de la racine du site.

Une fois cette étape faite pour chaque site, se rendre à la racine de l'installation de lodel, et exécuter tous les scripts présents dans le répertoire lodel/install/upgrade/ dans l'ordre sauf 1.0.0.php :
* monserver:/var/www/lodel# php lodel/install/upgrade/1.0.1.php
* monserver:/var/www/lodel# php lodel/install/upgrade/1.0.2.php
Lors de prochaines mises à jour, les scripts 1.0.* seront à exécuter de la même manière.
