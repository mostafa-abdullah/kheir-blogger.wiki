To run the server, you will need to make some configuration to connect to the database, setup mail server and other things. 

First of all, you will need to install all dependencies. Considering you have [composer](https://getcomposer.org/) installed, run the command 
```
$ composer install
```

To configure environment variables, you can duplicate `.env.example`, rename the copy `.env` and edit its contents. Here are the most important things that you will need to configure.

### - App Key `APP_KEY`
This key is used to encrypt all your data, like sessions. To generate a new key, you can run the artisan command:
```
$ php artisan key:generate
```

### - JWT Secret Key `JWT_SECRET`
This key is used in encoding and decoding JWTs that are used in token-based authentication. In this project, these tokens are used for the mobile application. To generate the key, run the artisan command:
```
$ php artisan jwt:generate
```
Unlike `key:generate`, this command will insert the key in `config/jwt.php`. Go there, find `secret`, take the key from there, replace it by `forge` and put the generated key in `.env`.

### - Database Host `DB_HOST`
The hostname or the IP address of the database server.

### - Database Name `DB_DATABASE`
The name of the database for the project data.

### - Database username `DB_USERNAME`
The username you use to log in to the database server.

### - Database password `DB_PASSWORD`
The password you use to log in to the database server. Make it empty if you don't log in with a password.

Now, you have the project configured with the database server. You can prep the database and populate it with the tables by using migrations.
```
$ php artisan migrate
```