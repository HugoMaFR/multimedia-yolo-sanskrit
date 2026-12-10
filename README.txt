==============================
# INSTRUCTIONS
==============================

- Ouvrir le lien Google Collab à https://colab.research.google.com/drive/1CgV-NkXkO2CORUH2-t7Nekb3o-MRMYIy?usp=sharing
- Se Connecter à une session Collab pour pouvoir faire tourner du code 
- Faire tourner la première cellule d'import
- Faire tourner la seconde cellule de code
- Si l'écran n'est pas descendu jusque l'interface, scroll jusqu'au résultat de l'execution 
- Une interface demande si vous souhaitez utiliser notre échantillon de manuscrits ou d'autres, répondre par oui pour les 21 choisis, ou par non (ou autre chose) pour rentrer les siens. Ne pas donner un manuscrit au dessus de 363
- Entrer, laisser le code s'executer 
- Résultat : 
	- Seront d'abord affichées les liens de chaque page analysée, et les liens des deux meilleures détections dessus 
	- Sont ensuite affichées les images de toutes les détections sur la sélection, en couleur et en gris selon des liens 3IF modifiés.


==============================
# DESCRIPTION DES FICHIERS
==============================
- DONNÉES -> Liens, et images d'évaluations

==============================
# RÉUTILISATION
==============================
- Faire une copie du collab sur votre Drive (ou sur un EDI)
- Modifier le lien du manifeste "url = xxx" ligne 12 par celui que vous souhaitez, puis Exécuter le code
- Lorsque le code s’exécute, dire non aux ID présélectionnés et rentrer vos ID


==============================
# SOURCES
==============================
- Oxford, Bodleian Library, MS. Ind. Inst. Sansk. 2. pour le manuscrit, le manifeste 3IF et les 21 images.
- Notesbooks du cours pour la majorité du code réutilisté (import de Yolo, utilisation de Yolo, Parcourir les résultats du modèle, etc)
- Documentation Yolo pour les appels d'éléments précis (confiance, catégorie de la détection, coordonnées, etc)
- Forums participatif (comme Stackoverflow) pour trouver des indication et aides sur des soucis précis (tel que le fait de parcourir un manifest json par python)
- GEMINI modèle 4 HYDROGEN pour de la recherche de bug et explications lors d'un disfonctionnement, ainsi que quelques bouts de code (comme la conversion de coordonnées Yolo en 3IF)


