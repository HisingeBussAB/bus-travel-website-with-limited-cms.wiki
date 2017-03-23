# Login authentication

### Main class: admincp\includes\classes\Login
### AJAX address: ajax/admindologin

## Methods:
### renderLoginForm()
includes the admin login page admincp/includes/pages/loginForm.php

### isLoggedIn()
Returns true if logged in state is set and verified, otherwise false.
This method will also regenerate loggin state: the session and the jwt token.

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

For standard login check we will check that the session is set. That the $_SERVER['HTTP_USER_AGENT'] in the session and token has not changed. That the JWT is valid and has the correct token and watermark inside. As well as that the login hasn't expired. 
For special sensitive operations we can also check that the REMOTE_ADDR matches the inital login and request a re-login if not.



