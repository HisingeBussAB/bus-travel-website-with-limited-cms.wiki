# Database structure

This is created by runonce/runonce.php. It is preferable to delete this file after initlizing the database.

## (table_prefix)_hammerguard
iphash CHAR(64)
time INT

This table stores SHA256 hashed ip and the time in unix timestamp seconds. All entries older then 1800 seconds get deleted when the table is accessed by hammerguard() in mainfunc.php


## (table_prefix)_logins
id INT NOT NULL PRIMARY KEY
username CHAR(64)
pwd CHAR(255)

This table stores the administrator user and password. The default is admin and password 12345. This can either be changed before initlizing in runonce.php or it be changed in the admin interface. This table is only supposed to have one user at id zero, though support for several users would work but you would have to add them to the database with your own code.
The password is stored using password_hash(PASSWORD_DEFAULT).


## (table_prefix)_loggedin
time INT,
microtime VARCHAR(40)
token CHAR(64)
salt CHAR(64)
user  CHAR(64)

This keeps track of logged in users. The time of the login in unix timestamp. The microtime usied in generation of the $_SESSION['LOGGED_IN_TOKEN']. The unique salt used in generating the $_SESSION['LOGGED_IN_USER']  (this salt is not stored in a session variabel). User is the username in plaintext.
