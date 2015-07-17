# Docker (Recommended OS X only)

1. Installing [Docker](https://docs.docker.com/installation/) and [docker-compose](https://docs.docker.com/compose/install/) and [docker-machine](https://docs.docker.com/machine/)
2. Make sure you have **curl** installed. **Recommend:** Using [Homebrew](http://brew.sh/) on OS X

	```bash
	brew install curl
	```

3. The below code will install everything mentioned in Step 1.
	
	```bash
		$ curl -sL https://gist.githubusercontent.com/MiLk/f08cc6b5ded20ef46c5b/raw/d44a35a3e07372118584d3bdaf2d5620e6b245c8/install.sh | sh
	```

4. After everything has installed we need to modify your bash file
	
	* Type this in terminal:

		```bash
		$ open ~/.bashrc (this will open it up in notepad or your default program)
		$ nano ~/.bashrc (this will open it up in a console editor)
		```

	* Copy this into the file (at the bottom) and save:

		```bash
		eval "$(docker-machine env docker-machine-dev)"
		```

5. Now we are going to check that everything installed correctly (and you haven't skipped anything)

	* Type this in terminal:

	```bash
	echo $DOCKER_HOST
	```

	The output should be something like this: **tcp://192.168.99.100:2376** (yours might be diffrent numbers)

	* Type this in terminal next:

	```bash
	echo $SHELL
	```
	The output should say: **/bin/bash**

	* Lastly type this:

	```bash
	docker-machine ls
	```
	The output should look something like this:

	NAME                 ACTIVE   DRIVER       STATE     URL                         SWARM

	**docker-machine-dev**            virtualbox   Running   **tcp://192.168.99.100:2376**

	* What is important is that your name is the same (and there might be a little '.' to show its active)


6. Build the containers:

    ```bash
    $ docker-compose build
    ```
7. Start the application:

    ```bash
    $ docker-compose up web
    ```
8. Find the port for the application:
 * On Linux with local Docker:

   ```bash
   $ xdg-open "http://$(docker-machine ip docker-machine-dev):$(docker-compose port web 3000 | cut -d':' -f2)"
   ```
  * On OSX with boot2docker:

    ```bash
    $ open "http://$(docker-machine ip docker-machine-dev):$(docker-compose port web 3000 | cut -d':' -f2)"
    ```

 * As a side note you may replace the "open" with "echo" if you want it to just output it into your terminal so you can copy and paste it directly into your web browser

If the dependencies change you will need to re-build the container, but otherwise your changes should propagate instantly.

9. Last few tips!

	* Make sure to keep the `$ docker-compose up web` running
	* You will have to keep refreshing the page until all the data loads (when the page is done loading, refresh, and repeat until it loads. Just so you know this could take 1-2 hours)
	* There is a good chance hummingbird won't even load and this is *most* likely not your fault and has to do with how hummingbird was coded (we are currently fixing this issue)
	* Jump to "General Instructions" which will explain how to pull hummingbird from github (and all the extra fun stuff you need to do)

# OS X
**Note:** *We recommend trying Docker Machine with the Docker instructions before you try this.*

1. Install [Homebrew](http://brew.sh/)
2. Install Ruby 2.1.3 (we recommend using [RVM](https://rvm.io/rvm/install))
3. Install the following packages from homebrew: `curl`, `v8`, `redis`, `imagemagick`, and `node`
4. Install [Postgres.app](http://postgresapp.com/)
5. Jump to "General Instructions"

# Ubuntu/Debian Linux

1. Set up the PGDG apt repository using [their instructions](https://wiki.postgresql.org/wiki/Apt)
2. Add the Postgresql package repository:

    ```bash
    $ echo "deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main" | sudo tee -a /etc/apt/sources.list.d/pgdg.list
    $ sudo apt-get update
    ```
3. Install the dependencies:

    ```bash
    $ sudo apt-get install curl build-essential git libcurl4-openssl-dev libreadline-dev \
                           libssl-dev libxml2-dev libxslt1-dev zlib1g-dev libpq-dev libpq5 \
                           python-psycopg2 pgdg-keyring postgresql postgresql-contrib
    ```
4. Install RVM:

    ```bash
    curl -L https://get.rvm.io | bash -s stable --ruby=2.1.3
    ```
6. Create a new database user for your user with:

   ```bash
   $ echo 'CREATE USER username' | psql -U postgres
   ```
7. Jump to "General Instructions"

# Windows

1. Make sure that you have VT-x or AMD-v enabled in your BIOS.
2. Download a copy of [Ubuntu](http://www.ubuntu.com/download/desktop)
3. Download and install [VirtualBox](http://virtualbox.org)
4. Open VirtualBox and create a new Virtual Machine.
  * You can choose whatever name you want but make sure to set the `type` to `other` and the `version` to `Other/Unknown (64bit)`.
  * All other settings don't need to be changed, you can however adjust the RAM and disk size for your need.
5. Start your new VM, select the Ubuntu ISO you previously downloaded, and run through the setup.
6. Open the VM's network settings (`Machine > Settings > Network`) and change the type of the adapter to `bridge`.
7. **(\*1)** Select `Device > Insert medium with guest extension` and run through the setup.
  * *If this isn't working, navigate to `/media/VBOXADDI...` in a terminal (just hit tab to autocomplete the version number)*
  * *Install Guest module via `sh VBoxLinuxAdditions.run`*
8. Select `Edit > Shared folders` in the VirtualBox Overview and click the **+** icon to add a new shared folder
9. Mount your shared folder in Linux by running the following in a terminal:

    ```bash
    $ sudo mount -t vboxsf name-of-the-folder path-to-folder-on-vm
    ```
10. Jump to "Linux Instructions" and come back when you're done with those *and* the "General Instructions"
11. Add your VM to your hosts file so you can access it at `hummingbird.dev`
  * In Linux, type `ifconfig` and copy the ip from your ethernet interface (usually named `eth0`)
  * In Windows, open `%systemroot%\system32\drivers\etc` and edit the file `hosts`
  * Add the ip you copied to the bottom of the file like:

    ```
    192.168.1.38 hummingbird.dev
    ```
 * Save the file and check if `hummingbird.dev:3000` works in your browser

**(\*1)** The following three steps describe a setup using the Virtual Box shared folders. However, the performance of shared folders is horrible. (Rendering the page can take up to one minute!) I guess they screwed up the filesystem handling since it worked all fine in earlier versions but for now, I'd suggest using a FTP based solution. Installing and configuring vsftpd and setting up WinSCP with Directory Sincing on the main machine works fine, although it's a pretty laborious workaround.

**(\*)** If you're using a windows machine, pay attention to [line endings](https://github.com/hummingbird-me/hummingbird/issues/29). They can be really annoying since they call a lot of errors that seems to be random at first. Also, you might want to use `git config core.autocrlf true` to ignore CR+LF diffs in GitHub4Windows if you decide to go with that instead of using a git shell.

# General Instructions
1. `git clone https://github.com/hummingbird-me/hummingbird.git`

2.	Make sure you have installed node:
	* curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.25.4/install.sh | bash ([NVM](https://github.com/creationix/nvm))
	* brew install node (if you have installed homebrew)	
3. Install `ember-cli` and `bower` from NPM with `npm install -g ember-cli bower`
4. Run `bundle install` in the project root
5. Run `bundle exec rake db:create db:structure:load db:seed` in the project root
6. Download the [database dump](https://slack-files.com/T025CNWM0-F04TCL9QX-42e5a92d04) and load it in by running `psql -d hummingbird_development < dump.sql` — if there's errors, ask in the Slack chat, we may need to update it.
7. `cd frontend` and run `npm install` and `bower install` (npm especially can take a while to run — I suggest grabbing a snack while it runs)
8. Start the server with `bundle exec foreman start`
9. Open `http://localhost:3000/` in your browser (it may show nothing, mash reload if that happens)

# Debugging
* If `redis`outputs an error while starting the bundle, navigate to `/var/log/redis` and check the log file via `tail r...` (autocomplete). It contains further instructions on how to solve the issue
* If `unicorn`failed starting `postgresql` with the error `no password supplied`, edit the `/etc/postgresql/9.2/main/pg_hba.conf` and replace the `peer` / `md5` in every uncommented line with `trust`, then reload the config by executing `select pg_reload_conf();` from the database prompt
* If the page itself displays database errors, check your user permissions or just `ALTER USER yourname WITH SUPERUSER` to bypass security
* If something complains that the wrong Ruby version is being used, try `rvm use 2.1.3`. If it's not working, use `rvm install 2.1.3` to install the ruby and `rvm use 2.1.3` to start it.  If the ruby is not available for install, follow [this guide]( http://stackoverflow.com/questions/9056008/installed-ruby-1-9-3-with-rvm-but-command-line-doesnt-show-ruby-v/9056395#9056395)