As a development team, we should endeavor to factor out all common concerns into their own Python module structure.  This, in turn, should translate to an install­able, RedHat-style RPM.  Fortunately, the BAIP Parser project repository structure follows a consistent workflow pattern that helps you manage your development environment with a few simple commands.

## The Python-based BAIP Git Repositories
All BAIP projects are hosted on [GitHub](https://github.com/loum)

### Cloning a Repo
The BAIP-Parser project is a top-level repo (a repo that actually provides project-specific functionality).  BAIP-Parser relies on other repos (dependency chain) that can also be cloned and modified as per these steps.  For example, BAIP-Parser requires [logga](https://github.com/loum/logga), [configa](https://github.com/loum/configa) and [daemoniser](https://github.com/loum/daemoniser).

To clone the BAIP Parser repo to your Linux development environment, on the command line enter:

    $ git clone https://github.com/loum/baip-parser.git

### Keeping your Local Project Tree Up-­to­-date
A `git clone` is a point­-in­-time representation of the upstream project repository.  As the upstream repo diverges from your `HEAD` you will want to periodically pull those changes into your own local copy:

    $ cd <proj_dir>
    $ git pull origin master

Applying the principles of [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) (and we should), `master` should contain the stable, potentially releasable cut of the code base at any time. Breaking `master` is a very naughty thing to do.

All `git` caveats apply here.  Google will have more information about how to stay current and avoid conflicts etc.

## The BAIP Project Repository Structure
Cloning a repository as per the notes above will create a directory relative to where you launched `git clone` from.  This is the top-level project directory within your local development environment.

The top-level project directory will be referred to as `<proj_dir>` which will also include the path from where you launched `git clone` in your local environment.

The files under `<proj_dir>` include:
* Makefile
** Standard `make­`-like behavior here.  Typical targets include:
* * * `test` to drive the project test harness
* * * `build` to create the RPMs for deployment
* * * `docs` to build the project documentation
* `doc`
* * The raw reStructuredText­-style markup that is used to build the project documentation with Sphinx
* `baip_parser`
* * project source code directory.  This could be any token but has been set to baip_parser to reflect the BAIP Parser project context
* `MANIFEST.in`, `README.txt`, `setup.cfg`and `setup.py` are all required by Python's `setuptools` which are required to build our RPM

    $ ls ­1 <proj_dir>
    doc
    Makefile
    MANIFEST.in
    baip_parser
    README.txt
    setup.cfg
    setup.py



