# Instruction
If you have some old version of postgres installed on your local linux machine, and some of them has some file deleted accidently which lead to error when you try to start it(messed up anyway), you can follow these steps to clean up your environment:

## Clean up
These are how postgres being installed on your machine:

_The /etc/postgresql/ folder is the config folder for your clusters._

_The /var/lib/postgresql/ folder is for data._

_The program binaries for each version are in separate folders usually in /usr/lib/postgresql/._

1. Use `pg_lsclusters ` to get the details about the clusters and note the data directory and log file for those clusters.

2. Use `pg_ctlcluster <version> <cluster> stop ` to stop the cluster.

3. Remove the data folder and the log file.

4. Finally remove the data and config. The data folder should be `/var/lib/postgres/data/<version>/<cluster>` but check the output of pg_lsclusters to be sure of this. 
The config for the cluster: All clusters will have their own config folder in `/etc/postgresql/<version>/<cluser>/`.

5. After cleaning, Verify that `pg_lsclusters `lists no database clusters

6. Delete everything related to postgres on your machine: `apt-get --purge remove postgresql\*`

## Re-install

1> download postgres into ubuntu system follow this: [part1](https://www.postgresql.org/download/linux/ubuntu/)

2> access to [part2](https://dev.to/ohaleks/set-up-wsl2-postgresql-and-phoenix-liveview-on-windows-3ol5)
    
    a> sudo service postgresql status   //to check status
    
    b> sudo service postgresql start    // start server
    
    c> sudo service postgresql status   //double check status is 'online' now

    d> sudo -u postgres psql            //start the server

## Several simple command

	\c database_name # switch to a database
	\dt # check data set
	\l # check data base
	\du # check user

To create a new user(for yourself), you can refer to this [link](https://medium.com/coding-blocks/creating-user-database-and-adding-access-on-postgresql-8bfcd2f4a91e)