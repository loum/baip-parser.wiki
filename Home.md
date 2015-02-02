As a development team, we should endeavor to factor out all common concerns into their own Python module structure.  This, in turn, should translate to an install­able, RedHat-style RPM.  Fortunately, the BAIP Parser project repository structure follows a consistent workflow pattern that helps you manage your development environment with a few simple commands.
## The Python-based BAIP Git Repositories
All BAIP projects are hosted on [GitHub](https://github.com/loum)

### Cloning a Repo
The BAIP-Parser project is a top-level repo (a repo that actually provides project-specific functionality).  BAIP-Parser relies on other repos (dependency chain) that can also be cloned and modified as per these steps.  For example, BAIP-Parser requires [logga](https://github.com/loum/logga), [configa](https://github.com/loum/configa) and [daemoniser](https://github.com/loum/daemoniser).

To clone the BAIP Parser repo to your Linux development environment, on the command line enter:
`git clone https://github.com/loum/baip-parser.git`
