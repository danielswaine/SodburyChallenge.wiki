You need to log into the server and do this whenever you deploy an app for the first time.

1. **Switch to the postgres system user:**
   ```
   $ sudo su - postgres
   ```

2. **Start the Postgres command line:**
   ```
   $ psql template1
   ```
   `template1` is just a default database which will always exist.

3. **Create a database role for the app:**
   ```
   # CREATE ROLE my_app WITH LOGIN PASSWORD 'XXX…XXX';
   ```
   where the password matches the database secret in `~/.rails/secrets`.  
   *Don't forget the semicolon!*

4. **Create the production database:**
   ```
   # CREATE DATABASE my_app_production OWNER my_app;
   ```
   *Semicolon!*

5. **Exit Postgres:**
   ```
   # \q
   ```

6. **Log out of the postgres account and back into your own:**
   ```
   $ exit
   ```

7. **Configure Postgres authentication:**  
   In `/etc/postgresql/9.3/main/pg_hba.conf`, find the line
   ```
   # "local" is for Unix domain socket connections only
   local   all             all                                     peer
   ```
   ~~and relpace `peer` with `md5`. This will allow *my_app* to log in using its
   database password.~~ *This doesn't seem to work with Unicorn. Change `peer` to
   `trust` instead.*

   Finally, run
   ```
   $ sudo service postgresql restart
   ```