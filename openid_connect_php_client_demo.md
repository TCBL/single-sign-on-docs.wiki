# OpenID Connect client demo (PHP language)

This page documents a minimalistic OpenID Connect client in PHP.

The source files of this demo client are available from Github and instructions on how to clone are given below.

The working demo can be visited on line at <https://tcblsso2.ilabt.imec.be:8443/demo/oidc/php/>.
Note that the URL of this demo resembles the URL of the TCBL SSO test/development server by coincidence, not on purpose.
By the way, the demo uses the ***TCBL SSO production server as its OP***.

The step numbers used below correspond to the steps in page [Single Sign On for TCBL](sso_for_tcbl).

For those interested, [here](gluu_server_settings) you can find relevant settings at the TCBL SSO production server's Gluu Server.
 

## Step 1: Set up your platform

This is our set up:

- Ubuntu 16.04.02 LTS
- Apache2 as web server; Certification Authority signed SSL certificate installed
- PHP installed on the platform and integrated into Apache2:
```
sudo apt-get install php libapache2-mod-php
```
- During development, we modify the following lines in `/etc/php/7.0/apache2/php.ini`:
```
display_errors = On
track_errors = On
```

## Step 2: Find an OpenID Connect RP library or plugin

We chose library [OpenID-Connect-PHP](https://github.com/jumbojett/OpenID-Connect-PHP)
(version 0.3.0 at the time of writing).

Before installing the library in a suitable directory, let's create such a directory,
and initialize it with our own source files copied from Github:
```
$ mkdir -p <a-webroot-directory>/demo/oidc/php

$ mkdir <a-temp-directory>
$ cd <a-temp-directory>
$ git clone https://github.com/TCBL/single-sign-on-docs
$ cp -ar single-sign-on-docs/demo/oidc/php <a-webroot-directory>/demo/oidc/php
$ cd ..
$ rm -rf <a-temp-directory>
```
Let Apache2 serve the `<a-webroot-directory>` over https.

A working example lives on server `tcblsso2.ilabt.imec.be`,  where `<a-webroot-directory>` equals `/srv/web`.
The PHP demo is accessible at <https://tcblsso2.ilabt.imec.be:8443/demo/oidc/php/>. 

For the library:
- Go to the demo directory:
```
$ cd <a-webroot-directory>/demo/oidc/php
```
- Install the additional php packages needed and the package manager:
```
$ sudo apt-get install php-curl php-json php-xml php-zip composer
```
- Install the library (this will create `composer.json`, `composer.lock` and the directory `vendor`, containing the library):
```
$ composer require jumbojett/openid-connect-php:0.3.*
```
 
## Step 3: Discover the OpenID Connect Provider

The issuer is our TCBL Single Sign On production server: `https://tcblsso.ilabt.iminds.be`.

We can view its configuration at <https://tcblsso.ilabt.iminds.be/.well-known/openid-configuration>. Have a look at the URLs and the claims.

## Step 4: Register your client

Our client library supports dynamic client registration, so this is easy.

We copy the template file `config.php.dist` to effective file `config.php` and complete the lines
to define our client name and the redirect URL we'll use:
```
// === URL of the OpenID Connect Provider (OP)
// TODO: set to the URL of the OP of your choice
const OP = 'https://tcblsso.ilabt.iminds.be';

// === URL the OP must redirect to
// TODO: set to the absolute URL of the page to redirect to after successful login
const REDIRECT_URL = 'https://tcblsso2.ilabt.imec.be:8443/demo/oidc/php/client_example.php';

// === URL the OP must redirect to after logout
// TODO: set to the absolute URL of the page to redirect to after successful logout
const LOGOUT_REDIRECT_URL = 'https://tcblsso2.ilabt.imec.be:8443/demo/oidc/php';

// === Client name of this demo
// TODO: set to the name the OP will use for this client
const CLIENT_NAME = 'temptemptemp OpenID Connect PHP demo client';
```

The code snippet that will do the dynamic client registration is located in `register_client.php` and looks as follows:
```php
// Initialize client object, set OP URL, redirect URL and name of the client app.
$oidc = new OpenIDConnectClient(OP);
$oidc->setRedirectURL(REDIRECT_URL);
$oidc->setClientName(CLIENT_NAME);

// Do the actual registration
$oidc->register();
```

A visit to <https://tcblsso2.ilabt.imec.be:8443/demo/oidc/php/register_client.php> executes
this code. If this results in error "The authorization server denied the request", this is probably due
to dynamic client registration not being enabled at the server! We know whom to contact for this...

But if it completes, the following code in `register_client.php` reads the returned client ID and client secret:
```php
// Get client ID and client secret
$client_id = $oidc->getClientID();
$client_secret = $oidc->getClientSecret();
```

Due to the simplicity of this demo, these values are not saved in a database, but printed to the rendered page.
We have to follow the on screen instructions...

![client_registered](img/client_registered.png)

... and modify our `config.php` as below (values masked with x's):
```
// === Client id
// TODO: set to the value printed for CLIENT_ID by register_client.php at completion of the dynamic client registration
const CLIENT_ID = '@!xxxx.xxxx.xxxx.xxxx!xxxx!xxxx.xxxx!xxxx!xxxx.xxxx.xxxx.xxxx';

// === Client secret
// TODO: set to the value printed for CLIENT_SECRET by register_client.php at completion of the dynamic client registration
const CLIENT_SECRET = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx';
```

... and contact the TCBL Single Sign On server admin to complete the settings that can't be done through the dynamic client registration.
The Logout redirect URL is optional.
 

## Signing in

Finally the interesting part! Now that we have a client registered and know its ID and secret, our registered
users can sign in.

In this demo, you can test this and see the authenticated user information as follows:
- if you were logged in before, close your browser first to forget your credentials
- visit <https://tcblsso2.ilabt.imec.be:8443/demo/oidc/php/>
- follow the ***Start*** link a first time; you will be redirected to the OP and it will display the login screen
- on the login screen, provide username and password an click ***Login***; the OP will display a request for permission screen
- on the request for permission screen, click ***Allow***; the OP will redirect you to the `REDIRECT_URL` (client_example.php of our demo)
- have a look at the scopes and claims that are shown as an illustration on the example page you're in
- click ***Back***; this will return you to the home page of the demo
- follow the ***Start*** link a second time
- note that you are still logged in and the OP skips the login screen and the request for permission screen; you're redirected
 to the `REDIRECT_URL` immediately

If a Logout redirect URL was registered, you can test logout as well:
- click ***Logout***; the OP will log you out and redirect you to the `LOGOUT_REDIRECT_URL` (the home page of our demo).
- follow the ***Start*** link a third time; since we are logged out, the behaviour now is the same as when clicked it the first time.



The code to sign in is located in `client_example.php` and looks like:
```php
$oidc = new OpenIDConnectClient(OP, CLIENT_ID, CLIENT_SECRET);
$oidc->setRedirectURL(REDIRECT_URL);

// Prepare authentication
$prompt = array('display' => 'page');
$oidc->addAuthParam($prompt);

// Scopes to be authorized by the end-user
foreach (SCOPES as $scope) {
        $oidc->addScope($scope);
}

// Authentication + authorization
$oidc->authenticate();
```

A code example to get one claim from the authorized user data (e.g. the first name):
```php
$fn = $oidc->requestUserInfo('given_name');
```

In the demo, the test code to get and print all available claims from the authorized user data
is located in `client_example.php` and looks like (after omitting the overhead lines):
```php
// Get all user info at once in one object
$userinfo = $oidc->requestUserInfo();

foreach (get_object_vars($userinfo) as $key => $value) {
        print('<dt>' . $key . '</dt><dd>' . $value . '</dd>');
}
```

What follows is only working if a Logout redirect URL was registered.

Clicking the *Logout* link in `client_example.php`, triggers a Javascript function that submits a hidden form...
```php
...
    <script type="text/javascript">
        window.onload = function() {
          var a = document.getElementById("logoutlink");
          a.onclick = function() {
            document.getElementById("logoutform").submit();
            return false;
          }
        }
    </script>
...
<a href="#" id="logoutlink">Logout</a>
...
<form style="display:none" name="logoutform" id="logoutform" action="logout.php" method="POST">
    <input type="hidden" name="accessToken" value="<?php echo $oidc->getAccessToken(); ?>" />
</form>
```

... which posts the needed `accessToken` to `logout.php`, where the library's `signOut()` method is finally called:
```php
$accessToken =$_REQUEST['accessToken'];
$oidc = new OpenIDConnectClient(OP, CLIENT_ID, CLIENT_SECRET);
$oidc->signOut($accessToken, LOGOUT_REDIRECT_URL);
```




 