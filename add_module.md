# How to add a module to Aversive++

You will need to get the git repository, see [install from sources](install_sources).

Modules in Aversive++ are managed by `git submodules` functionnality.
Modules should be placed in the `modules` directory, and will be automatically compiled into the Aversive++ library.
Take care to add the module's dependencies, if they are not already in the library.

## Add a module

The submodule should have been created like explained in [this tutorial](new_module).

```bash
cd modules
git submodule add <repository_url>
```

## Mastering git submodule

Better to read the [official documenation](https://git-scm.com/book/en/v2/Git-Tools-Submodules) ;)
