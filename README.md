## 2.

``` 
<!doctype html>
<html lang="en" dir="ltr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
```




## 3.

```
  <!doctype html>
<html lang="en" dir="ltr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
```


## 4.
DRIVER    VOLUME NAME
local     dockerfile_db_data


## Part 2/ 2.

CONTAINER ID   IMAGE            COMMAND                  CREATED          STATUS          PORTS                                         NAMES
c0c0886a6ac0   shitty_app:1.0   "docker-entrypoint.s…"   36 seconds ago   Up 36 seconds   0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp   shitty_app


## Part 2/ 3.

```
> Shitty webapp for B3 Dev TP1@1.0.0 dev
> nodemon src/app.js

[nodemon] 3.1.11
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,cjs,json
[nodemon] starting `node src/app.js`
Server running at http://localhost:3000
```

## Part 2/ 4.

 <!DOCTYPE html>
    <html>
      <head>
        <title>HTTP Cat</title>


## Part 2/ 5.


### docker ps
```
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS                                         NAMES
75077869fddb   5-app        "docker-entrypoint.s…"   46 seconds ago   Up 45 seconds   0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp   app
82cd5423ed8f   phpmyadmin   "/docker-entrypoint.…"   2 minutes ago    Up 46 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp       5-pma-1
0bcf52625e36   mysql:8.4    "docker-entrypoint.s…"   2 minutes ago    Up 46 seconds   3306/tcp, 33060/tcp                           5-db-1
```

### docker compose logs

```
app    |
app    | > Shitty webapp for B3 Dev TP1@1.0.0 dev
app    | > nodemon src/app.js
app    |
pma-1  | AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.23.0.2. Set the 'ServerName' directive globally to suppress this message
db-1   | 2025-12-15 11:29:19+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.7-1.el9 started.
db-1   | 2025-12-15 11:29:19+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
db-1   | 2025-12-15 11:29:19+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.7-1.el9 started.
db-1   | '/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
db-1   | 2025-12-15T11:29:19.989155Z 0 [System] [MY-015015] [Server] MySQL Server - start.
db-1   | 2025-12-15T11:29:20.318806Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.7) starting as process 1
db-1   | 2025-12-15T11:29:20.327352Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
db-1   | 2025-12-15T11:29:20.614059Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
db-1   | 2025-12-15T11:29:20.887085Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
db-1   | 2025-12-15T11:29:20.887138Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
pma-1  | AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.23.0.2. Set the 'ServerName' directive globally to suppress this message
app    | [nodemon] 3.1.11
db-1   | 2025-12-15T11:29:20.890996Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
pma-1  | [Mon Dec 15 11:29:19.345370 2025] [mpm_prefork:notice] [pid 1:tid 1] AH00163: Apache/2.4.65 (Debian) PHP/8.3.28 configured -- resuming normal operations
pma-1  | [Mon Dec 15 11:29:19.345518 2025] [core:notice] [pid 1:tid 1] AH00094: Command line: 'apache2 -D FOREGROUND'
db-1   | 2025-12-15T11:29:20.937759Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
db-1   | 2025-12-15T11:29:20.937973Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.7'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
app    | [nodemon] to restart at any time, enter `rs`
app    | [nodemon] watching path(s): *.*
app    | [nodemon] watching extensions: js,mjs,cjs,json
app    | [nodemon] starting `node src/app.js`
app    | Waiting for database... (1/30)
app    | Database ready
app    | Server running on port 3000
```

### curl http://localhost:8080
```
StatusCode        : 200
StatusDescription : OK
Content           : <!doctype html>
```

### curl http://localhost:3000
```
StatusCode        : 200
StatusDescription : OK
Content           :
                        <h1>Simple DB App</h1>
                          <img src="https://http.cat/images/200.jpg" alt="HTTP Cat 200 - OK">
```

### docker volume ls
```
DRIVER    VOLUME NAME
local     5_db_data
local     dockerfile_db_data
local     dockerfile_pg_data
```