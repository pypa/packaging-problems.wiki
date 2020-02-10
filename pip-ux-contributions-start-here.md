# Introduction

The purpose of this page is to be the beginning point for a UX contributor to the Python Packaging project.

It has a collection of resources explains the Python packaging ecosystem, and provides links to more detailed information.

## Python information sources

https://wiki.python.org/psf/
https://wiki.python.org/

- [A glossary of terms used in different package management](https://github.com/themanifest/package-management-glossary)
- The [Python packaging glossary of terms](https://packaging.python.org/glossary/#).

### Podcasts
[The Manifest podcast](https://manifest.fm/episodes) is about software package management.

It explores the technical details of package management, the stories and the history of various projects, and the communities around them too, with a package manager maintainer interview every 2 weeks.

### Conference talks

[FOSDEM 2020 talk on managing dependencies in Python](https://fosdem.org/2020/schedule/track/dependency_management/)


[Panel on Package managers: resolve differences](https://fosdem.org/2020/schedule/event/package_management_panel/)


## What is Python Packaging

- [The Python Packaging user guide](https://packaging.python.org/)
- [An overview of packaging for Python](https://packaging.python.org/overview/)

If you come across a term that's not clear, look at the [Python glossary of terms](https://packaging.python.org/glossary/#).

Python is a general-purpose programming language and so designed to be used in many ways.

Python’s flexibility is why the first step in every Python project must be to think about the project’s audience and the corresponding environment where the project will run. This helps to avoid future headaches.

Packaging is all about target environment and deployment experience. There are many answers to the questions above and each combination of circumstances has its own solutions. With this information, the following overview will guide you to the packaging technologies best suited to your project.

The way Python is packaged depends on who the users of the project will be.

### Packaging for "Python technical development" usage
These are Python native distribution tools. They are mostly built for distributing reusable code, called libraries, between developer. Libraries are building blocks, not complete applications.

- Python [modules](https://packaging.python.org/overview/#python-modules) are great for sharing simple scripts and snippets
- Python [source distributions](https://packaging.python.org/overview/#python-source-distributions) - useful for distributing multiple files but difficult for wide-distribution
- Python [binary distributions](https://packaging.python.org/overview/#python-binary-distributions) -

### Packaging for "achieving users goal" usage
Here general usage means: usage is focused on using the Python language to the achieve the users goal, as opposed to the development of Python software.

These usages seem to focus on web service and mobile application development, scientific based usages, running (Python) applications, and managing computer infrastructure.

- Python [frameworks](https://packaging.python.org/overview/#depending-on-a-framework) - used where applications are commonly used or are complex for a framework to become more than a convenience
- Platforms - [Heroku, Google App Engine](https://packaging.python.org/overview/#service-platforms)
- [Web browsers and mobile applications](https://packaging.python.org/overview/#web-browsers-and-mobile-applications)
- [pre-installed Python](https://packaging.python.org/overview/#depending-on-a-pre-installed-python)
- [Separate distribution ecosystems](https://packaging.python.org/overview/#depending-on-a-separate-software-distribution-ecosystem) like Homebrew (for users and developers), Anaconda (for academic, analytical and data-oriented environments)
- [making executable Python software](https://packaging.python.org/overview/#bringing-your-own-python-executable). Examples are py2app, py2exe
- [for running application packages as lightweight images](https://packaging.python.org/overview/#bringing-your-own-userspace) using operating-system-level virtualization. Examples are appimage, flatpak.
- [managing computer infrastructure](https://packaging.python.org/overview/#bringing-your-own-kernel)
- [development of hardware](https://packaging.python.org/overview/#bringing-your-own-hardware)

## Key Python installation and packaging projects

All most relevant Python installation and packaging projects are listed with full explanation, links to repositories, IRC channels, and mailing lists on the [Python packaging wiki](https://packaging.python.org/key_projects/).

### bandersnatch
A PyPI mirroring client designed to efficiently create a complete mirror of the contents of PyPI.

The [Python packaging user guide](https://packaging.python.org/key_projects/#bandersnatch) has a full explanation with mailing lists, repos and IRC channels.

### distlib
A library which implements low-level functions that relate to packaging and distribution of Python software.

The [Python packaging user guide](https://packaging.python.org/key_projects/#distlib) has a full explanation with mailing lists, repos and IRC channels.

### packaging
Core utilities for Python packaging used by pip and setuptools.

Most Python users rely on this library without needing to explicitly call it; developers of the other Python use its functionality to parse, discover, and otherwise handle dependency attributes.

The [Python packaging user guide](https://packaging.python.org/key_projects/#packaging) has a full explanation with mailing lists, repos and IRC channels.

### pip
The most popular tool for installing Python packages, included with modern versions of Python. It provides the essential core features for finding, downloading, and installing packages from PyPI and other Python package indexes.

The [Python packaging user guide](https://packaging.python.org/key_projects/#pip) has a full explanation with mailing lists, repos and IRC channels.

### Pipenv
Aims to bring the best of all packaging worlds to the Python world. It harnesses Pipfile, pip, and virtualenv into one single toolchain.

It aims to help users manage environments, dependencies, and imported packages on the command line.

The [Python packaging user guide](https://packaging.python.org/key_projects/#pip) has a full explanation with mailing lists, repos and IRC channels.

### pipfile

Pipfile and it's sister Pipfile.lock are a higher-level application-centric alternative to pip’s lower-level requirements.txt file.

[Python packaging user guide](https://packaging.python.org/key_projects/#pipfile)

### Python Packaging User Guide
The [Python packaging user guide](https://packaging.python.org/key_projects/#python-packaging-user-guide)

### readme_renderer
A library that package developers use to render their user documentation (README) files into HTML from markup languages

Developers call it on its own or via twine, as part of their release management process, to check that their package descriptions will properly display on PyPI.

The [Python packaging user guide](https://packaging.python.org/key_projects/#readme-renderer) has a full explanation with mailing lists, repos and IRC channels.

### setuptools
A collection of enhancements to the Python distutils that allow you to more easily build and distribute Python distributions, especially ones that have dependencies on other packages.

The [Python packaging user guide](https://packaging.python.org/key_projects/#easy-install) has a full explanation with mailing lists, repos and IRC channels.

### twine
The primary tool developers use to upload packages to the Python Package Index or other Python package indexes. It is a command-line program that passes program files and metadata to a web API.

The [Python packaging user guide](https://packaging.python.org/key_projects/#twine) has a full explanation with mailing lists, repos and IRC channels.

### virtualenv
A tool which uses the command-line path environment variable to create isolated Python Virtual Environments, much as venv does.

The [Python packaging user guide](https://packaging.python.org/key_projects/#virtualenv) has a full explanation with mailing lists, repos and IRC channels.

### Warehouse
The current codebase powering the Python Package Index (PyPI). It is hosted at pypi.org. The default source for pip downloads.

The [Python packaging user guide](https://packaging.python.org/key_projects/#warehouse) has a full explanation with mailing lists, repos and IRC channels.

### wheel
Offers the bdist_wheel setuptools extension for creating wheel distributions, also offers it's own command line utility for creating and installing wheels.

The [Python packaging user guide](https://packaging.python.org/key_projects/#wheel) has a full explanation with mailing lists, repos and IRC channels.
