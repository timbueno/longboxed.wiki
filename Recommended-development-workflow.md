Set up the developer environment [described](https://github.com/timbueno/longboxed/wiki/Setting-up-a-development-environment) in the wiki.

Once you have set up the developer environment described above, working on the project is as simple as:

1. `$ vagrant up`
2. `$ vagrant ssh`
3. `$ workon longboxed`
4. `$ cd /vagrant`
5. `$ python wsgi.py`

Make sure you are currently working in the `develop` branch:

`$ git status`



You can then edit your code on your local machine as normal. The /vagrant directory in the virtual machine is linked to your project directory!


When you are finished working for the day:

1. Exit the SSH session
2. `vagrant halt`