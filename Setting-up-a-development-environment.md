# Step 1: Get Docker & Friends

### OSX / Windows
Install [Docker Toolbox](https://www.docker.com/docker-toolbox) which contains `docker`, `docker-compose`, and `docker-machine`.

After Docker Toolbox is installed, run the program 'Docker Quickstart Terminal' to set-up your docker machine. This will, by default, create a docker machine named `default` on which we will run our hummingbird containers.

### Linux
Use your distribution's package manager to install `docker` and `docker-compose`.

# Step 2: Get your Hummingbird
Clone the Hummingbird repository from GitHub from `git@github.com:hummingbird-me/hummingbird.git`    
     
Make sure to navigate to the repository directory `cd hummingbird`

# Step 3: Build and get it up in the air
In order to build and run, run the setup scripts via `./bin/setup && ./bin/start`

If you get the following error message:
```bash
ERROR: Couldn't connect to Docker daemon - you might need to run `docker-machine start default`.
```
You should confirm that you've ran 'Docker Quickstart Terminal' and if so - attempt the command again in a new terminal window.

# Step 4: Test if it's flying
Find the address and port for the application and open it in your browser.
- On Linux with local docker: `xdg-open "http://localhost:3000"`
- OSX / Windows with docker machine: `open "http://$(docker-machine ip default):${$(docker-compose port nginx 80)//0[.:]/}"`

If the dependencies change you will need to re-build the container, but otherwise your changes should propagate instantly.

     
     
     
=====
     
     
     


# ProTips

	* Make sure to keep the `$ docker-compose up web` running
	* You will have to keep refreshing the page until all the data loads (when the page is done loading, refresh, and repeat until it loads. Just so you know this could take 1-2 hours)
	* There is a good chance hummingbird won't even load and this is *most* likely not your fault and has to do with how hummingbird was coded (we are currently fixing this issue)
	* Jump to "General Instructions" which will explain how to pull hummingbird from github (and all the extra fun stuff you need to do)

9. Debugging (read this if you have any errors or just want to check everything installed correctly)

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