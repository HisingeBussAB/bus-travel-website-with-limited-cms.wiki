# Login authentication

### Main class: admincp\includes\classes\Login
### AJAX address: ajax/admindologin

## Methods:
### renderLoginForm()
includes the admin login page admincp/includes/pages/loginForm.php

### isLoggedIn()
#### Checks:
* $_SESSION exists as expected
* Checks HTTP_USER_AGENT is not changed again session
* Checks if DB entry for the login session exists
* If LOGIN_IP_LOCK is true check that REMOTE_ADDR match db entry
* Check signature and decode JWT with key from DB
* Check content of JWT userid, tokenid, sitewide stamp and useragent

#### On accept:
* Regenerate the JWT and store the new token and new key in DB.


### setLogin()
#### Checks:
* Method is POST
* Form token = Session token
* User OR password not empty
* reCaptcha with admincp/includes/pages/reCaptcha::tryReCaptcha()
* If username exists in db
* If username and password match password_verify()

#### Session state after login:
* $_SESSION['isloggedin'] = userID (db key index for username)
* $_SESSION['useragent']  = hash('sha256', $_SERVER['HTTP_USER_AGENT'])
* $_SESSION['id'] = hash('sha256', microtime()) (identifier for the current loggin)

#### JWT state after login:
*  'iat'  => Current UNIX timestamp 
*  'jti'  => base64_encode(openssl_random_pseudo_bytes(96))
*  'iss'  => $_SERVER['SERVER_NAME']
*  'nbf'  => Current UNIX timestamp 
*  'exp'  => Current UNIX timestamp + 80 (after taking login a reload has to occur within 80 sec)
*  'data' => 
*    'userId'   => userID         
*    'stamp'    => JWT_STAMP (watermark from config.php)
*    'userAgent'=> hash('sha256', $_SERVER['HTTP_USER_AGENT']) 
* JWT-key: base64_encode(openssl_random_pseudo_bytes(96)) . JWT_KEY_PEPPER;   

#### DB tableprefix_loggedin state after login:
* user     = userID
* ip       = hash('sha256', $_SERVER['REMOTE_ADDR'])
* jwtkey   = JWT-key(above) . JWT_KEY_PEPPER
* jwttoken = jti(above)
* time     = UNIX timestamp on first login
* sessionid= sessionid above (identifier for the current loggin)

Note that we only expect to have a single user logged in and only that sporadically. This is only for the administrator interface and hence efficiency is not a priority in the way this is set up.

#### Timeouts:

The inactivity timeout is controlled by the JWT expired parameter and set to 5440 seconds by default.
A page load or form submission is valid activity.

There is also a maximum limit of 43200s that a login can last from first login. It is unlikely that someone will hit this limit without hitting the inactivity limit forcing a new login.




