# Login authentication

The login is verified and checked by admin-cp/php/take-login.php, this should be accessed via ajax call from admin-cp/login.php.

All sessions are using the sec_session_start() in mainfunc.php. Note that the secure flag can be changed in config.php, it should be set to true if SSL hosting is at all possible.

take-login.php will need to pass the following checks to allow login:
* hammerguard() - checks if $_SERVER['REMOTE_ADDR'] is a valid IP or sets it to 0.0.0.0 then checks that hammering is not occurring from a hash of that value.
* Checks that the method is POST
* Checks that FIXED_LOGIN_TOKEN is set in session from the login page.
* Checks that a random token has been set in session at login page and that the same has been sent along with the form.
* Checks Googles reCAPTCHA.
* Applies trim and FILTER_SANITIZE_STRING to username. Ask database with prepared PDO if it exists.
* If the user exists trim input password, get password from database and compare with password_verify().

Note that passwords are salted with FIX_PWD_SALT before applying password_hash() or verify_password()!

If these checks are passed login is granted and 200 is returned. If not the script will exit with a 403 response code.

Upon successful login the (table_prefix)_loggedin table is cleared of all entries older then 14400 seconds.
A new database entry for this login is created and session variables are altered according to the following:

### Unique variables used
* $uniquesalt = bin2hex(openssl_random_pseudo_bytes(32))
* $sessionsalt = bin2hex(openssl_random_pseudo_bytes(6))
* $microtime = microtime(false);

### Session
* $_SESSION['LOGGED_IN_TOKEN'] (sha256 hash)
    * internal user id
    * $microtime
    * $sessionsalt
    * LOGGED_IN_TOKEN_SALT
* $_SESSION['LOGGED_IN_USER'] (sha256 hash)
    * internal user id
    * $_SERVER['HTTP_USER_AGENT'] (SANITIZE_STRING)
    * $uniquesalt
    * LOGGED_IN_USER_SALT
* $_SESSION['USER'] = internal user id
* $_SESSION['MICROTIME'] = $microtime

### Database
* token = same as $_SESSION['LOGGED_IN_TOKEN']
* salt = $uniquesalt
* user = internal user id
* time = time of login unix timestamp

This means the LOGGED_IN_TOKEN can't be rebuilt from the database only because it doesn't store the microtime and sessionsalt. While LOGGED_IN_USER can't be rebuilt from the session alone because the session does not store the unique salt.

TODO:
The IF logged in check will rebuild the LOGGED_IN_TOKEN and the LOGGED_IN_USER and compare the hashes. The LOGGED_IN_TOKEN and internal user id will be the same in the database and session. The function should first construct the LOGGED_IN_TOKEN hash then look for it in the database and construct the LOGGED_IN_USER hash and compare them with the current session. 

It maybe be possible to guess the microtime, but it would also require our fixed salts to have been compromised to rebuild the token hash.