# Configure the remote repository
* Open your vle configuration file (`~/.vle/vle.conf`)
* change the repository adress in the line `vle.remote.url=http://www.vle-project.org/pub/1.1`

# Install a package
* update your locale info : `vle -R update`
* list installed packages : `vle --list`
* list remote packages : `vle -R search ".*"`
* install remote package : `vle -R install package_name`