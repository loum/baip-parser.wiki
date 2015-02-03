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
  * Standard `make­`-like behavior here.  Typical targets include:
    * `test` to drive the project test harness
    * `build` to create the RPMs for deployment
    * `docs` to build the project documentation
* `doc`
  * The raw reStructuredText­-style markup that is used to build the project documentation with Sphinx
  * `baip_parser`
  * project source code directory.  This could be any token but has been set to baip_parser to reflect the BAIP Parser project context
* `MANIFEST.in`, `README.txt`, `setup.cfg`and `setup.py` are all required by Python's `setuptools` which are required to build our RPM

From the command line:

    $ ls ­1 <proj_dir>
    doc
    Makefile
    MANIFEST.in
    baip_parser
    README.txt
    setup.cfg
    setup.py

## Test Driven Development (TDD) Support
Since the TDD workflow pattern requires frequent calls to the test harness, the command itself has been factored into the Makefile.  To invoke the unit test harness for the project simply run `make test` from within the <proj_dir>:

    $ cd <proj_dir>
    $ make test
    ...
    2014­06­25 14:00:38,785 DEBUG:: Bogus.bogus_tuple set to "('tuple item 3', 'tuple item 4')"
    2014­06­25 14:00:38,787 DEBUG:: Bogus.bogus_tuple set to "()"
    ok
    ------------------------------------------------------------------------------
    XML: nosetests.xml
    ------------------------------------------------------------------------------
    Ran 24 tests in 0.095s
    OK

`OK` denotes successful completion of the unit tests.  `OK` is also a trigger used within the Jenkins CI tool.

## Project Documentation
To build the project documentation, use the `docs` target within the Makefile:

    $ cd <proj_dir>
    $ make docs
    PYTHONPATH=. sphinx­1.0­build ­b html doc/source doc/build
    Running Sphinx v1.0.8
    loading pickled environment... not yet created
    ...
    build succeeded.

Sphinx will create a web browse­able directory structure with content taken directly from the source code. To sample the content, you can spin up the project's simple web server and navigate to your server's IP at port 8888 using any web browser.  To start the project web server:

    $ cd <proj_dir>/doc/build
    $ ./http_server.py

The project's web server is very simple and will block your command line.  To kill the web server use `Ctrl­-C`

## RPM Package Build
Python's [setuptools](https://pypi.python.org/pypi/setuptools/12.0.5) drives the project's RPM build.  Again, this is managed via the Makefile:

    $ cd <proj_dir>
    $ make build
    ...
    moving build/bdist.linux-­x86_64/rpm/SRPMS/python­-baip-parser-­0.0.1-1.src.rpm ­> dist
    moving build/bdist.linux­-x86_64/rpm/RPMS/noarch/python­-baip-parser-0.0.1­-1.noarch.rpm ­> dist

A successful build will create an RPM bundle under the `<proj_dir>/dist` directory:

    $ cd <proj_dir>
    $ ls ­-1 dist
    python­-baip-parser-0.0.1­-1.noarch.rpm
    python­-baip-parser-0.0.1­-1.src.rpm
    python­-baip-parser-0.0.1-1.tar.gz

`python­-baip-parser-0.0.1­-1.noarch.rpm` is the package that should eventually be deployed to your preferred package hosting solution.