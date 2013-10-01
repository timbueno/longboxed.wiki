Before you start:
* Make sure you have the python package manager, `pip` installed.
* If you use OSX having `brew` installed might be useful as well.

1. Install Vagrant
    * [Download Vagrant](http://www.vagrantup.com)
    * Install Vagrant with installer
2. Install Ansible
`pip install ansible`
2. Clone into the project:
    * `git clone https://github.com/timbueno/longboxed.git`
3. Change into the project's working directory
    * `cd longboxed`
4. You are currently on the `master` branch. Switch to `develop` branch.
    * `git fetch origin`
    * `git checkout -b develop origin/develop`
5. Open the project in your favorite text editor
    * Mine happens to be [Sublime Text](http://www.sublimetext.com)
6. Create a new file based off of: `devops/vars/initial_provision_vars.yml.template`
7. Save the new file without the `.template` extension
    * The defaults in this file are enough for a development environment.
    * We do not keep the actual provision variables in source control to keep our production server secure.
8. Start the Vagrant development environment
    * Start: `vagrant up`
    * The provisioner (ansible) will install all dependencies necessary.
9. SSH into the Vagrant environment
    * `vagrant ssh`
10. Create a python virtualenv for our project
    * `mkvirtualenv longboxed`
    * The next time you come to work on the project type: `workon longboxed`
11. Change into the linked directory.
    * `cd /vagrant`
    * This directory mirrors your local machine. Any files placed in the longboxed directory on your local machine appear in the `/vagrant` directory as well.
    * This allows you to edit files on your local machine and test them in a linux environment seamlessly!
12. Install longboxed python requirements into virtual environment.
    * `pip install -r requirements.txt`
13. Instantiate the Postgres database
    * `alembic upgrade head`
14. Setup Roles for users
    * `python manage.py create_roles`
14. Finally, run the longboxed application
    * `python wsgi.py`
15. Go to your browser and navigate to the website.
    * `localhost:3000`
16. You should see the flask application come to life!
    * You do not currently have any comic books in the database.

Notes:
* To stop the Vagrant environment: `vagrant halt`
* To destroy (delete) the Vagrant environment: `vagrant destroy`