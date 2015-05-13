# OS X

1. Install [Homebrew](http://brew.sh/)
2. Install Ruby 2.1.3 (we recommend using [RVM](https://rvm.io/rvm/install))
3. Install the following packages from homebrew: `curl`, `v8`, `redis`, `imagemagick`, and `node`
4. Install [Postgres.app](http://postgresapp.com/)
5. Jump to "General Instructions" section.

# Ubuntu/Debian Linux
1. Set up the PGDG apt repository http://www.postgresql.org/about/news/1432/
2. Add the Postgresql package repository via `sudo add-apt-repository ppa:pitti/postgresql`
3. Update packagelist via `sudo apt-get update`
4. Install the needed packages via `sudo apt-get install vim ntp curl build-essential git libcurl4-openssl-dev libmysqlclient-dev libreadline-dev libssl-dev libxml2-dev libxslt1-dev zlib1g-dev libpq-dev libpq5 python-psycopg2 pgdg-keyring postgresql-9.2 postgresql-contrib-9.2`
5. Install RVM via `\curl -L https://get.rvm.io | bash -s stable --ruby=2.1.3`
 * Check the current ruby version via `ruby -v`, if it's not set to 2.1.3, try the following
  * *Use `rvm use 2.1.3`. If it's not working, you first need to install this ruby.*
  * *Use `rvm install 2.1.3` to install the ruby and `rvm use 2.1.3` to start it.*
  * *If the ruby is not available for install, follow [this guide]( http://stackoverflow.com/questions/9056008/installed-ruby-1-9-3-with-rvm-but-command-line-doesnt-show-ruby-v/9056395#9056395)*
6. Create a new database user for your user with:
   ```
   $ echo 'CREATE USER username' | psql -U postgres
   ```
7. Jump to "General Instructions"

# Windows

This setup is using `Ubuntu` running inside `VirtualBox` on a Windows machine.  
Cursive lines are bugfixes and/or optional, just read them carefully and decide what to do.

1. Make sure that you have enabled the `VT-x` / `AMD-v` settings in your BIOS,  
 otherwise VirtualBox will not boot correctly.
* Download a copy of `Ubuntu` from http://www.ubuntu.com/download/desktop
* Download and Install `VirtualBox` from http://virtualbox.org
* Open `VirtualBox` and create a new `Virtual Machine (VM)`.
 * You can choose whatever name you want but make sure to set the `type` to `other` and the `version` to `Other/Unknown (64bit)` even though it has an Ubuntu option
 * All other settings don't need to be changed, you can however adjust the RAM and disk size for your need.
* Start your new VM and select the `Ubuntu image` you previously downloaded and run through the setup.
* Open the VM's network settings (`Machine > Settings > Network`) and change the type of the adapter to `bridge`.
* **(\*1)** Select `Device > Insert medium with guest extension` and run through the setup.
	* *If this isn't working, navigate to `/media/VBOXADDI...` autocomplete it (version number)*
	* *Install Guest module via `sh VBoxLinuxAdditions.run`*
* Select `Edit > Shared folders` in the VirtualBox Overview and click the `+` icon to add a new shared folder
* Mount your shared folder via `sudo mount -t vboxsf name-of-the-folder path-to-folder-on-vm`
* Follow the Linux instructions from this point onwards. 
* Optionally, you can add your VM as a host so you can access the site from your host system (Windows)
 * Type `ifconfig` and copy the ip from your ethernet interface (usually `eth0`)
 * Navigate to `%systemroot%\system32\drivers\etc` on windows and edit the file `hosts`
 * Add the ip you copied and the name you want to link it on a new line: `192.168.1.38 hummingbird.cb`
 * Save the file and request the url in your webbrowser to see if it works `hummingbird.cb:3000`

**(\*1)** The following three steps describe a setup using the Virtual Box shared folders. However, the performance of shared folders is horrible. (Rendering the page can take up to one minute!) I guess they screwed up the filesystem handling since it worked all fine in earlier versions but for now, I'd suggest using a FTP based solution. Installing and configuring vsftpd and setting up WinSCP with Directory Sincing on the main machine works fine, although it's a pretty laborious workaround.

**(\*)** If you're using a windows machine, pay attention to [line endings](https://github.com/hummingbird-me/hummingbird/issues/29). They can be really annoying since they call a lot of errors that seems to be random at first. Also, you might want to use `git config core.autocrlf true` to ignore CR+LF diffs in GitHub4Windows if you decide to go with that instead of using a git shell.

# General Instructions

1. `git clone https://github.com/hummingbird-me/hummingbird.git`
2. Install `ember-cli` and `bower` from NPM with `npm install -g ember-cli bower`
3. Run `bundle install` in the project root
4. Run `bundle exec rake db:create db:structure:load db:seed` in the project root
5. Download the database dump (TODO: add db dump)
6. `cd frontend` and run `npm install` and `bower install` (npm especially can take a while to run — I suggest grabbing a snack while it runs)
7. Start the server with `bundle exec foreman start`
8. Open `http://localhost:3000/` in your browser (it may show nothing, mash reload if that happens)

# Debugging
* If `redis`outputs an error while starting the bundle, navigate to `/var/log/redis` and check the log file via `tail r...` (autocomplete). It contains further instructions on how to solve the issue
* If `unicorn`failed starting `postgresql` with the error `no password supplied`, edit the `/etc/postgresql/9.2/main/pg_hba.conf` and replace the `peer` / `md5` in every uncommented line with `trust`, then reload the config by executing `select pg_reload_conf();` from the database prompt
* If the page itself displays database errors, check your user permissions or just `ALTER USER yourname WITH SUPERUSER` to bypass security