# Create a new module

## Initialize the git repository

```bash
git init
git remote add origin <your_repository>
```

## Add the module template

There is a template for new modules, that you can use : 

```bash
git remote add module https://github.com/AversivePlusPlus/template-module.git
git pull module master
```

The main advantage of this repository is that you can pull new commits if there is a change in the compilation chain.

You can also optionally add a BSD 3-Clause License to you repository : 

```bash
git remote add license https://github.com/AversivePlusPlus/template-license.git
git pull license master
```

Be careful, however : The copyright is given to Xenomorphales. If you don't want that, you should change the License's copyright statement, or not use this repository.

## Save it to the server

```bash
git push -u origin master
```

## Add the module to the library

Especially if your module has dependencies, you will not be able to compile it as-is.
The module need to be included into a library.
Pleases, follow [this tutorial](add_module) to add it to your local copy of Aversive++