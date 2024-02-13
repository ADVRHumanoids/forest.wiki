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

Recipes are yaml files that contains instructions on how to fetch (and build) a package and its dependecies, if any.

The following recipe is a simple yet complete example:
```yaml
clone:
  type: git
  server: github.com
  repository: advrhumanoids/xbot2.git
  tag: devel

build:
  type: cmake
  args:
    - -DXBOT2_DEBUG_PRINTS=TRUE
    - -DCMAKE_EXPORT_COMPILE_COMMANDS=ON

depends: 
  - XBotInterface
  - matlogger2
  - xbot_msgs
  - srdfdom
```

There are no mandatory sections in a recipe, but we can see that a recipe that builds from sources is usually composed of three sections:
- [clone](#clone)
- [build](#build)
- [depends](#depends)

## clone

This section describes how to fetch a package from remote.
There are currently three options: **git**, **deb** and **custom**.

### git

```yaml
clone:
  type: git
  server: <server_domain>   # e.g github.com, gitlab.com
  repository: <username>/<reponame>.git
  tag: default_tag
  tag_if:   # optional
    specific_mode: another_tag   # use with foret grow <recipe> -m another_tag
  recursive: true   # optional (default: false), fetch git submodules too
  ros_src: true   # optional (default: false), create symlink in ros_src workspace folder
  proto: http   # optional (default: ssh), specify a protocol to use when fetching from remote 
```

### deb

```yaml
clone:
  type: deb
  debname: <deb_name_as_in_apt_install>
```

### custom

```yaml
clone:
    type: custom
    cmd:
        - <bash>
```

## build

This section describes how to build (and install) a package from source. There are currently three options: **cmake** and **custom**.


### cmake
```yaml
build:
  type: cmake
  args:
    - -D<ARG_NAME>=<ARG_VALUE>
  args_if:
    a_mode: 
      - -D<ARG_NAME>=<ARG_VALUE>
  skip_if:
    - <python>   # eval_string
  cmakelists: .
  target: install
```

### custom

```yaml
build:
  type: custom
  cmd:
    - <bash>
```

### (optional): pre_build and post_build sections
```yaml
pre_build:
    - <bash> 

pre_build_if: 
  a_mode:
    - <bash>

post_build:
    - <bash>

post_build_if:
  another_mode:
    - <bash>
```

## depends

```yaml
depends: 
  - <recipe_name>
  - <another_recipe_name>
  ...

depends_if:
  a_mode:
    - <yet_recipe_name>
    ...
```