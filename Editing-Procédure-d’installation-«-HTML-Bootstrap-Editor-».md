Cette procédure s'adresse à ceux qui utilisent présentement le plugin «atto_reciteditor» (contexte de mise à niveau).

Le plugin “[atto_reciteditor](https://github.com/cssbe-distance-learning/mp-atto-reciteditor/releases)” a été remplacé par  “[moodle-tool_htmlbootstrapeditor](https://github.com/cssbe-distance-learning/moodle-tool_htmlbootstrapeditor/releases)” et “[moodle-atto_htmlbootstrapeditor](https://github.com/cssbe-distance-learning/moodle-atto_htmlbootstrapeditor/releases) ”. Ces changements n’ont d’impact que pour les administrateurs Moodle. Nous avons apporté ces changements en raison de l’arrivée prochaine de Tiny MCE. Le plugins est maintenant divisé en 2 parties. La principale partie “moodle-tool” contient le plugin alors que “moodle-atto” est l’extension permettant l’intégration de l’éditeur à l’intérieur de la barre Atto. Lors de l’installation, les gabarits (créés à partir de atto_reciteditor) de chaque utilisateur seront migrés à l’intérieur du nouveau plugin. L’interface utilisateur demeure inchangée, mis à part quelques améliorations apportées au plugin.

Procédure d’installation

**Récupérer la clé API Pixabay existante**

1. Récupérer votre clé API Pixabay Admin=> Plugins => Éditeur HTML Bootstrap

**Installer les deux nouveaux plugins**

1. Télécharger et installer la dernière version disponible à partir de https://github.com/cssbe-distance-learning/.github/wiki/Repositories 
2. Fournir votre clé API Pixabay lors de l’installation du nouveau plugin.

**Ajuster la configuration de la barre Atto**

1. Accéder au panneau de réglages. Admin=> Plugins => Réglages barre Atto
2. À l’intérieur de la rubrique «Configuration barre d'outils», localiser l’ancienne version de l’éditeur qui se  nomme «reciteditor» et la remplacer par «htmlbootstrapeditor» en déplaçant celui-ci et en supprimant «reciteditor» . 

**Valider l’installation du nouvel éditeur**


1. À l’intérieur d’un cours, créer une page et accéder à l’éditeur en cliquant sur l’icône associée
2. Glisser-déposer une image et cliquer sur celle-ci afin d’afficher ses propriétés
3. Cliquer sur  «Banque d’images Pixabay» afin de valider le bon fonctionnement de l’API

**Désinstallation**

1. Désinstaller l’ancienne version “[atto_reciteditor](https://github.com/cssbe-distance-learning/mp-atto-reciteditor/releases)” 
2. Purger les caches du serveur