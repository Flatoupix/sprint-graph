# Sprint Graph

Prototype de fiche de sprint en Vue 2 et Vuetify 2. L’interface de [App.vue](src/App.vue) affiche le nom et la description d’un sprint d’exemple. Le bouton « Click » déplie la liste des membres. Le champ ajoute un nom avec Entrée.

## Portée du prototype

Les données vivent dans le composant et disparaissent au rechargement. Le nom du dépôt évoque un graphique, mais cette version explore uniquement la fiche et ses interactions.

## Essai local

Le projet utilise Vue CLI 3 et un verrou Yarn. Dans un environnement compatible avec cet ancien outillage, utiliser Yarn Classic.

```sh
yarn install --frozen-lockfile
yarn serve
```

Ouvrir la page indiquée par le serveur, déplier la liste, ajouter un nom puis recharger. La liste initiale doit réapparaître. La suppression par la croix reste à vérifier, car le gestionnaire passe un nom à une méthode qui attend un indice.

`yarn build` produit le paquet de production. Le [manifeste](package.json) ne définit ni script de test ni lint.

La répartition des contributions humaines et automatisées n’est pas documentée.
