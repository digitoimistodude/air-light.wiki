## Using Air-light with our WordPress stack and development environment

This is an option we at here [Dude agency](https://github.com/digitoimistodude) use.

**Please note:** This way requires many packages and is a bit of work to get up and running. We recommend you read all the documentation thoroughly. You can always use [your own setup and try option 2](#option-2-use-in-your-own-wordpress-instance-and-with-your-own-development-environment-like-docker-local-by-flywheel-or-mamp).

1. Follow instructions to install [macos-lemp-stack](https://github.com/digitoimistodude/macos-lemp-setup#installation-steps)
2. Ensure that http://localhost works and ~/Projects is linked to /var/www and both exist
3. Install [dudestack](https://github.com/digitoimistodude/dudestack#installation) by following instructions provided in the repository
4. Install [debuggers for gulp and for your editor](https://github.com/digitoimistodude/air-light#debuggers)
5. Create a new project by using dudestack's `createproject` command (explained [here](https://github.com/digitoimistodude/dudestack#starting-a-new-project-with-createproject-bash-script))
6. From Terminal cd into **bin folder** like `cd /path/to/where/you/cloned/air-light/bin`
7. Run `sh newtheme.sh` \- the script takes care of the rest \(updates textdomain with your project name\, checks updates for air and npm packages\, runs npm install\, fetches devpackages\, sets up gulp\, cleans up the leftover files and activates the theme via wp\-cli\)
8. Cd back to project directory `cd ~/Projects/yourproject`, run `gulp` and start coding