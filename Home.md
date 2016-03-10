For usage, see the python-ldap page: http://www.python-ldap.org

## Developer notes

### Workflow

- The `cvs` branch contains only python-ldap code.
- The `master` branch has the Python3 port, is tested automatically
- The `release` branch is the base for tags, ensures we match upstream versioning
- Tags in `python-ldap-XXXX` are for upstream releases, `pyldap-XXXX` for the Python3 port
- Pull requests are preferably made from branches in personal forks

### Fixes and features

- Fixes and improvements should go to the upstream `python-ldap` project
- Bugfixes to `pyldap`-specific code will be merged locally
- When bugs in the `pyldap`-specific code require a new release, it will be numbered `X.Y.Z.1`, where `X.Y.Z` is the base `python-ldap`/`pyldap` release being fixed.

### Importing CVS

The command to pull the upstream repository to a local "cvs" branch is:

    git cvsimport -v -d:pserver:anonymous@python-ldap.cvs.sourceforge.net:/cvsroot/python-ldap -o cvs python-ldap