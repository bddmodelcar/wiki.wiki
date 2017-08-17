How to monitor all computers at once:

# Run once per client machine
```bash
sudo apt-get --assume-yes install dsh
```

Now create a `~/.ssh/config` file and add all of the machines to it. Here is an example:
```
Host bdd3.tspankaj.com 
    User sauhaarda
    Port 1022
Host bdd6.tspankaj.com 
    User sauhaarda
    Port 1022
Host bdd5.dyn.berkeley.edu
    User sauhaarda
    Port 1022
Host bdd4.dyn.berkeley.edu
    User sauhaarda
    Port 1022
```

Create a `~/.dsh/machines.list` file. In this file put in all of the host names from your ssh config. Here is an example:
```
bdd3.tspankaj.com
bdd6.tspankaj.com
bdd4.dyn.berkeley.edu
bdd5.dyn.berkeley.edu
```
