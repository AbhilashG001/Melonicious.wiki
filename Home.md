## Welcome to the Melonicious wiki!

This page has everything to help you get started with Melonicious development.

# Configure remotes

When a repository is cloned, it has a default remote called `origin` that points to your fork on GitHub, not the original repository it was forked from. To keep track of the original repository, you should add another remote named `upstream`:

The easiest way is to use the https URL:

`git remote add upstream https://github.com/AbhilashG97/Melonicious.git`

or if you have ssh set up you can use that URL instead:

`git remote add upstream git@github.com:AbhilashG97/Melonicious.git`


# Architecture Guidelines 
To know about the architectural pattern that is being followed in this project, please view [here](https://github.com/AbhilashG97/Melonicious/wiki/Architecture-Guidelines).
