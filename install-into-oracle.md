## install the package to local machine

`npm -g install noradle-oracle-server`

or

`npm -g install git+https://github.com/noradle/noradle-oracle-server.git`

noradle-oracle-server have no code to run in OS, 
no other package will rely on it to run,
so npm install globally is ok.

## Install NORADLE engine schema objects

  Change working directory into this project directory,
use sqlplus to login into the target oracle database as sysdba,
then execute install.sql script file. Example like this:

```
cd `npm -g root`
cd noradle-oracle-server
sqlplus "sys/password@targetdb as sysdba"
start install
```

Or if you are on the db server, simply run this.

```
cd noradle-oracle-server
sqlplus "/ as sysdba" @install.sql
```

or all-in-one way

```
cd noradle-oracle-server && sqlplus "sys/password@targetdb as sysdba" @install
```

install from http works also, it's much simpler

```
sqlplus "/ as sysdba" @http://static.noradle.com/repo/noradle/oracle/install.sql
```

Note: noradle core objects will be installed into schema named 'PSP' by default.  
**PSP** is abbreviation for "PL/SQL Server Page", just like PHP, JSP does.  
"psp user" stand for noradle core schema name in noradle document.