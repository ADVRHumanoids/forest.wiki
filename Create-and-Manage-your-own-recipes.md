# Create and manage your own recipes

## Collection of Recipes

A collection of recipes is simply a folder that contains a subfolder called recipes as show below.

```bash
your_collection_of_recipes
    ├── not_a_recipe.whatever
    └── recipes
        ├── one_recipe.yaml
        ├── another_recipe.yaml
        └── yet_another_recipe.yaml        
```

Just put your collection of recipes inside the recipes folder of your forest workspace and you'll be able to grow your recipes ([```forest grow one_recipe```](add link to grow command))

```bash
your_forest_ws
    ├── build
    ├── .forest
    ├── install
    ├── recipes
    │   └── your_collection_of_recipes
    │       ├── not_a_recipe.whatever
    │       └── recipes
    │               ├── one_recipe.yaml
    │               ├── another_recipe.yaml
    │               └── yet_another_recipe.yaml      
    ├── ros_src
    ├── setup.bash
    └── src
```

For easier management of your collection of recipes it is suggested to convert them into a git repository. Furthermore, if the repository is hosted somewhere in the remote universe (Github, Gitlab, ...), you can add your collection of recipes to your forest workspace using the [```forest add-recipes```](add link to add-recipes command) command. As a reference you can check [multidof_recipes](https://github.com/ADVRHumanoids/multidof_recipes): a collection of recipes used by the [Humanoid and Human Centered Mechatronics](https://hhcm.iit.it/) team at the Italian Institute of Technology.

## Recipe Structure

Recipes are yaml files

There are no mandatory sections in a recipe


