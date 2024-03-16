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
- il commence (tout le temps ?) par 000
- il n'est pas nécessairement valide ?

### Pourquoi des erreurs de code-barres

- le code-barres du produit peut avoir changé, mais cela n'a pas été mis à jour dans KASO
- dans KASO un produit peut être rattaché à plusieurs code-barres (grâce à la table "Code Catalogue")

### Exemples

|Produit|Image|Commentaire|
|---|---|---|
|riz (vrac)|<img src="https://github.com/elefan-grenoble/observatoire_produits/assets/7147385/f969a12b-6634-4773-b4c0-8b5749c47990" alt="" height="200"/>|code-barres valide|
|bouteilles de vin|<img src="https://github.com/elefan-grenoble/observatoire_produits/assets/7147385/61771daf-6ef6-4909-8c47-a530acf79893" alt="" height="200"/>|code-barres non valides|