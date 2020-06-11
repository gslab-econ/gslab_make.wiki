# Documentation

Continuous integration for documentation has been implemented using [Github Actions](https://github.com/features/actions). Every commit on the master branch will initiate Github Actions to push a commit updating the package documentation using [Sphinx](https://www.sphinx-doc.org/en/master/). The package documentation is then deployed to the [repository website](https://gslab-econ.github.io/gslab_make/).

# Testing

Continuous integration for testing has been implemented using [Github Actions](https://github.com/features/actions). Every commit on the master branch will initiate Github Actions to run a partial test suite using `unittest`. Note that the whole test suite cannot be run via Github Actions as certain tests require proprietary software such as Stata. These tests will need to be run manually. 