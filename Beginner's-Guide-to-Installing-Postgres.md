Here are the steps I took for setting up Postgres with Recogito on our Pelagios Linux server.

__Step 1.__ Install PostgreSQL via the package manager (see [here]
(http://www.postgresql.org/download/linux/ubuntu/)). In my case (Ubuntu 12.04 LTS), the default package
was Postgres version 9.1. I installed version 9.2 instead though, through _ppa:pitti/postgresql_.
  
__Step 2.__ After the database server is running, create a user, a database (e.g. both named 'recogito') 
and set the new user as the database owner:

```
sudo -u postgres psql

...

CREATE USER recogito ;
ALTER USER recogito WITH ENCRYPTED PASSWORD 'your_password' ;
CREATE DATABASE recogito ;
ALTER DATABASE recogito OWNER TO recogito ;
```

__Step 3.__ After configuring the user's password, edit the file ``/etc/postgresql/9.2/main/pg_hba.conf`` to
use MD5 authentication. Add the line:
  
```
local   all             recogito                                md5
```

__Step 4.__ Restart the database server (``sudo service postgresql restart``) for the changes to take
effect and test the login:

```
psql recogito recogito
```

__Step 5.__ Set up Recogito to access your database. In the file ``conf/application.conf``
configure the database connection like so: 

```
# Postgres configuration example
db.default.driver="org.postgresql.Driver"
db.default.url="jdbc:postgresql://localhost/recogito"
db.default.user="recogito"
db.default.password="your_password"
```