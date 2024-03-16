https://github.com/elefan-grenoble/kaso-tool

## Gestion des code-barres

### Qu'est-ce qu'un code-barres ?

Un code-barres est composé habituellement 13 chiffres : https://fr.wikipedia.org/wiki/EAN_13
- les deux ou trois premiers correspondent au pays de provenance du produit, ou à une classe normalisée de produits
- les 4 ou 5 suivants sont le numéro de membre de l’entreprise participant au système EAN
- les 4 ou 5 suivants sont le numéro d’article du produit ainsi marqué
- le treizième est une clé de contrôle calculée en fonction des douze précédents

Outil pour vérifier si le code est valide : https://eancheck.com/

### Générer un code-barres

Certains produits viennent sans code-barres, KASO s'occupe d'en générer un.
- il commence souvent par 000000
