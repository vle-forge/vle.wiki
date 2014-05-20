# Configure the remote repository
* Open your vle [configuration file](VLE-configuration-file-for-vle-1.1)
* Add a repository to the remote line configuration : different repositroes are separated by a coma, eg. change the repository adress in the line `vle.remote.url=http://www.vle-project.org/pub/1.1` with `vle.remote.url=http://www.vle-project.org/pub/1.1,http://UrlToMydistribution`

# Install a package
* update your locale info : `vle -R update`
* list installed packages : `vle --list`
* list remote packages : `vle -R search ".*"`
* install remote package : `vle -R install package_name`