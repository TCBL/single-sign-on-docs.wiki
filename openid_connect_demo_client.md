This page explains how to use Single Sign-On functionality ***within the TCBL project*** using [OpenID Connect](http://openid.net/connect/), and how to configure the [Gluu Server](https://www.gluu.org/) to start using it. Then a minimalistic demo client is explained.

Before implementing something, it is not a bad idea to read a bit about the protocol first to understand the basics. There is plenty of documentation on the website of OpenID Connect.

The Gluu-specific documentation on OpenID Connect can be found [here](https://gluu.org/docs/ce/2.4.4/admin-guide/openid-connect/).

## 1. Find a client library
While OpenID Connect is still in development, there are some working [libraries](http://openid.net/developers/libraries/) out there that can make your life easy. These libraries typically perform all steps described below transparantly or with minimal effort. There are also plugins available for CMSes like Wordpress and Drupal.

If you don't find a library that suits, you can of course write a client on your own.

For our demo client, we use [OpenID-Connect-PHP](https://github.com/jumbojett/OpenID-Connect-PHP).

## 2. Discovery
An OpenID Connect server uses different endpoints for different tasks, e.g. register a client, authorization, requesting user information, ... and can have a number of configuration options. To automatically get the endpoints and other configuration, the protocol defines [Discovery](http://openid.net/specs/openid-connect-discovery-1_0.html) - [Gluu docs](https://gluu.org/docs/ce/admin-guide/openid-connect/#configuration-discovery). 

### 2.1 Find the issuer (optional)
First, the client needs find the URL of the OpenID Connect Provider (OP), called the issuer. We use a WebFinger request, with a parameter `resource=https://tcblsso.ilabt.iminds.be` (doesn't matter here) and `rel=http://openid.net/specs/connect/1.0/issuer` as defined in the spec.

Example: our service as URL `https://tcblsso.ilabt.iminds.be`. So sending a GET request with the mentioned parameters using curl:

    $ curl 'https://tcblsso.ilabt.iminds.be/.well-known/webfinger?resource=https%3A%2F%2Ftcblsso.ilabt.iminds.be&rel=http%3A%2F%2Fopenid.net%2Fspecs%2Fconnect%2F1.0%2Fissuer'

gives:

```javascript
{
    "subject": "https://tcblsso.ilabt.iminds.be",
    "links": [{
        "rel": "http://openid.net/specs/connect/1.0/issuer",
        "href": "https://tcblsso.ilabt.iminds.be"
    }]
}
```
*Subject* is the given resource, but the client is interested in the `"href": "https://tcblsso.ilabt.iminds.be"` part, as this is the issuer. For our service, it is always the same as the service URL, i.e. `https://tcblsso.ilabt.iminds.be`.

### 2.2 Get the server (OP) configuration
Now that the issuer is known, the client can ask for the configuration of the OP. This is done by sending a GET request to the configuration location of the issuer (which is `/.well-known/openid-configuration`):

    $ curl https://tcblsso.ilabt.iminds.be/.well-known/openid-configuration

And gives:

```javascript
{
    "issuer": "https://tcblsso.ilabt.iminds.be",
    "authorization_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/authorize",
    "token_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/token",
    "userinfo_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/userinfo",
    "clientinfo_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/clientinfo",
    "check_session_iframe": "https://tcblsso.ilabt.iminds.be/oxauth/opiframe",
    "end_session_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/end_session",
    "jwks_uri": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/jwks",
    "registration_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/register",
    "validate_token_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/validate",
    "federation_metadata_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/federationmetadata",
    "federation_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/oxauth/federation",
    "id_generation_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/id",
    "introspection_endpoint": "https://tcblsso.ilabt.iminds.be/oxauth/seam/resource/restv1/introspection",
    "scopes_supported": [
        "address",
        "openid",
        "uma_protection",
        "uma_authorization",
        "clientinfo",
        "email",
        "user_name",
        "profile",
        "mobile_phone",
        "phone"
    ],
    "response_types_supported": [
        "code",
        "code id_token",
        "token",
        "token id_token",
        "code token",
        "code token id_token",
        "id_token"
    ],
    "grant_types_supported": [
        "authorization_code",
        "implicit",
        "urn:ietf:params:oauth:grant-type:jwt-bearer"
    ],
    "acr_values_supported": ["internal"],
    "auth_level_mapping": {"-1": [["internal"]]},
    "subject_types_supported": [
        "public",
        "pairwise"
    ],
    "userinfo_signing_alg_values_supported": [
        "HS256",
        "HS384",
        "HS512",
        "RS256",
        "RS384",
        "RS512",
        "ES256",
        "ES384",
        "ES512"
    ],
    "userinfo_encryption_alg_values_supported": [
        "RSA1_5",
        "RSA-OAEP",
        "A128KW",
        "A256KW"
    ],
    "userinfo_encryption_enc_values_supported": [
        "RSA1_5",
        "RSA-OAEP",
        "A128KW",
        "A256KW"
    ],
    "id_token_signing_alg_values_supported": [
        "HS256",
        "HS384",
        "HS512",
        "RS256",
        "RS384",
        "RS512",
        "ES256",
        "ES384",
        "ES512"
    ],
    "id_token_encryption_alg_values_supported": [
        "RSA1_5",
        "RSA-OAEP",
        "A128KW",
        "A256KW"
    ],
    "id_token_encryption_enc_values_supported": [
        "A128CBC+HS256",
        "A256CBC+HS512",
        "A128GCM",
        "A256GCM"
    ],
    "request_object_signing_alg_values_supported": [
        "none",
        "HS256",
        "HS384",
        "HS512",
        "RS256",
        "RS384",
        "RS512",
        "ES256",
        "ES384",
        "ES512"
    ],
    "request_object_encryption_alg_values_supported": [
        "RSA1_5",
        "RSA-OAEP",
        "A128KW",
        "A256KW"
    ],
    "request_object_encryption_enc_values_supported": [
        "A128CBC+HS256",
        "A256CBC+HS512",
        "A128GCM",
        "A256GCM"
    ],
    "token_endpoint_auth_methods_supported": [
        "client_secret_basic",
        "client_secret_post",
        "client_secret_jwt",
        "private_key_jwt"
    ],
    "token_endpoint_auth_signing_alg_values_supported": [
        "HS256",
        "HS384",
        "HS512",
        "RS256",
        "RS384",
        "RS512",
        "ES256",
        "ES384",
        "ES512"
    ],
    "display_values_supported": [
        "page",
        "popup"
    ],
    "claim_types_supported": ["normal"],
    "claims_supported": [
        "birthdate",
        "country",
        "name",
        "email",
        "email_verified",
        "given_name",
        "gender",
        "inum",
        "family_name",
        "updated_at",
        "locale",
        "middle_name",
        "nickname",
        "phone_number_verified",
        "picture",
        "preferred_username",
        "profile",
        "zoneinfo",
        "user_name",
        "website"
    ],
    "service_documentation": "http://gluu.org/docs",
    "claims_locales_supported": ["en"],
    "ui_locales_supported": [
        "en",
        "es"
    ],
    "scope_to_claims_mapping": [
        {"address": [
            "formatted",
            "postal_code",
            "street_address",
            "locality",
            "country",
            "region"
        ]},
        {"openid": ["inum"]},
        {"uma_protection": []},
        {"uma_authorization": []},
        {"clientinfo": [
            "name",
            "inum"
        ]},
        {"email": [
            "email_verified",
            "email"
        ]},
        {"user_name": ["user_name"]},
        {"profile": [
            "name",
            "family_name",
            "given_name",
            "middle_name",
            "nickname",
            "preferred_username",
            "profile",
            "picture",
            "website",
            "gender",
            "birthdate",
            "zoneinfo",
            "locale",
            "updated_at"
        ]},
        {"mobile_phone": ["phone_mobile_number"]},
        {"phone": [
            "phone_number_verified",
            "phone_number"
        ]}
    ],
    "claims_parameter_supported": true,
    "request_parameter_supported": true,
    "request_uri_parameter_supported": true,
    "require_request_uri_registration": false,
    "op_policy_uri": "http://ox.gluu.org/doku.php?id=oxauth:policy",
    "op_tos_uri": "http://ox.gluu.org/doku.php?id=oxauth:tos",
    "http_logout_supported": "true",
    "logout_session_supported": "true"
}
```

The client can use this information to register. Especially the endpoints are interesting (and also necessary to perform a manual client registration).

## 3. Client registration
Before a client can act as a Relying Party (RP) and thus act on behalf of a user, it has to be registered at the OP. Gluu supports [Dynamic Client Registration](http://openid.net/specs/openid-connect-registration-1_0.html) or manual client registration.

### 3.1 Server settings *(only for sysadmins of the Gluu server)*
In order to work as expected, the default settings on the server might nog be enough. Here are a few settings that might be adjusted.

#### 3.1.1 Scopes
OpenID Connect lets clients query user information using scopes. as explained [here](http://openid.net/specs/openid-connect-core-1_0.html#ScopeClaims). Upon registration, a client can provide a list of scopes it is interested in. A client cannot ask a claim (= bit of user info, see [Claims](http://openid.net/specs/openid-connect-core-1_0.html#Claims)) that is not included in one of these scopes.

The Gluu server only enables the `openid` scope by default, which is mandatory, but gives no identifyable user data. So if you want additional scopes to be enabled (and you probably would), you have to enable them.

* Log in as a user with administration rights at <https://tcblsso.ilabt.iminds.be>.
* Click on **OpenID Connect** -> **Scopes** in the left panel ([direct link](https://tcblsso.ilabt.iminds.be/identity/scope/inventory)). Click on the `Search` button to list all scopes. You should see something like this:

![scopes](img/scopes.png)

Only if the last column, `Default` is set to `True`, the scope is enabled. In this example, the scopes `email`, `profile` and `openid` are enabled. You can change the value by clicking on the display name of the scope and change the value of `Default scope`.  As said before, don't disable the `openid` scope.

Now clients that register dynamically will be able to use these scopes.

### 3.2. Dynamic Client Registration
OpenID Connect specifies [Dynamic Client Registration](http://openid.net/specs/openid-connect-registration-1_0.html), which allows client applications to register themselves without manual administration on the OP. ([Gluu API doc](https://gluu.org/docs/ce/2.4.4/api-guide/openid-connect-api/#openid-connect-register-client-api)). Most libraries support this, so this is to prefer above manual registration.

In our PHP [library we use for the demo](https://github.com/jumbojett/OpenID-Connect-PHP), client registration is easy. This is the code:

```php
<html>
<head><title>Dynamic client reg</title></head>
<body>

<?php
require 'vendor/autoload.php';

// initialize client object, set OP URL, redirect URL and name of the client app.
$oidc = new OpenIDConnectClient("https://tcblsso.ilabt.iminds.be/");
$oidc->setRedirectURL('https://tcblsso.ilabt.iminds.be/tcbl/test/openidconnect/client_example.php');
$oidc->setClientName('openid connect client demo');

// Do the actual registration
$oidc->register();

// get the client ID and the secret
$client_id = $oidc->getClientID();
$client_secret = $oidc->getClientSecret();

// print the values (don't do this in a production environment!)
print('Client ID: ' . $client_id . '<br>');
print('Client secret: ' . $client_secret);

?>
</body>
<html>

```

Surfing to this page (<https://tcblsso.ilabt.iminds.be/tcbl/test/openidconnect/register_client.php>) registers a new client with name 'openid connect client demo', and prints the ID and secret of the client, e.g.:

```
Client ID: @!B299.C5FF.69CC.BD4C!0001!67F5.84E6!0008!0C1A.C7DE
Client secret: 16931fd3-2acb-4113-a120-4995f11e3048
```

Later on, you will use this ID and secret to ask for a token to communicate with the OP.

**NOTE:** Do **not** use this link to register your application, it is intended for this demo only!

In the Gluu server (if you have administration rights), you can check if your client is registered by clicking on **OpenID Connect** -> **Clients** ([direct link](https://tcblsso.ilabt.iminds.be/identity/client/inventory)). If you then fill something like `demo` in the search field and click `Search`, you should see the client listed:

![clients](img/clients.png)

This image lists 2 clients with the same display name because I clicked the link twice. But these are separate clients.

If you click on the display name of a client, you can modify it. This can also be done using the API via the [PUT](https://gluu.org/docs/ce/2.4.4/api-guide/openid-connect-api/#registerput) method.

Listing client info is also possible [using the API](https://gluu.org/docs/ce/2.4.4/api-guide/openid-connect-api/#api-for-oxauth-clientinfo).

### 3.3 Manual client registration.

Though not recommended, it is sometimes easier or the only option to register a client application manually. For client owners: ask us what to do. We will need the right client parameters in order to perform the registration. Hopefully these are documented in your library.

**Only Gluu sysadmins:**
* Click **OpenID Connect** -> **Clients** , then click the button `Add Client`. ([direct link](https://tcblsso.ilabt.iminds.be/identity/client/manage/add))
* Then a form is displayed, where you can fill in the required fields and some optional fields, if necessary. 
* Click `Add` at the bottom.

For a full explanation, see the [Gluu docs](https://gluu.org/docs/ce/2.4.4/admin-guide/openid-connect/#client-registration-configuration).

## 4. Signing in

Finally the interesting part! Now that we have a client registered and know it's ID and secret, we can start the OpenID Connect flow. From the [docs](http://openid.net/specs/openid-connect-core-1_0.html#Overview):

The OpenID Connect protocol, in abstract, follows the following steps.

1. The RP (Client) sends a request to the OpenID Provider (OP).
1. The OP authenticates the End-User and obtains authorization.
1. The OP responds with an ID Token and usually an Access Token.
1. The RP can send a request with the Access Token to the UserInfo Endpoint.
1. The UserInfo Endpoint returns Claims about the End-User.

These steps are illustrated in the following diagram:

```
+--------+                                   +--------+
|        |                                   |        |
|        |---------(1) AuthN Request-------->|        |
|        |                                   |        |
|        |  +--------+                       |        |
|        |  |        |                       |        |
|        |  |  End-  |<--(2) AuthN & AuthZ-->|        |
|        |  |  User  |                       |        |
|   RP   |  |        |                       |   OP   |
|        |  +--------+                       |        |
|        |                                   |        |
|        |<--------(3) AuthN Response--------|        |
|        |                                   |        |
|        |---------(4) UserInfo Request----->|        |
|        |                                   |        |
|        |<--------(5) UserInfo Response-----|        |
|        |                                   |        |
+--------+                                   +--------+
```

### 4.1 Demo

Our demo allows to sign in and get the name and the email address from the user:
<https://tcblsso.ilabt.iminds.be/tcbl/test/openidconnect/>. This is best done in a "clean" browser where you are not logged in in the Gluu server and cookies are deleted, or you will not see the login redirect...

This is the code:

```php
<?php
require 'vendor/autoload.php';

// Initialize the client object. parameters: OP URL, client ID, client secret
$oidc = new OpenIDConnectClient('https://tcblsso.ilabt.iminds.be',
                                '@!B299.C5FF.69CC.BD4C!0001!67F5.84E6!0008!0C1A.C7DE',
                                '16931fd3-2acb-4113-a120-4995f11e3048');
$oidc->setRedirectURL('https://tcblsso.ilabt.iminds.be/tcbl/test/openidconnect/client_example.php');

// makes the server prompt for a login. This implementation takes an array as input
$prompt = array('prompt' => 'consent', 'display' => 'page');
$oidc->addAuthParam($prompt);

// Add desired scopes. The 'openid' scope is mandatory!
$oidc->addScope('openid');
$oidc->addScope('profile');
$oidc->addScope('email');

// Actual authentication and authorization
$oidc->authenticate();

// Request user info.
$name = $oidc->requestUserInfo('name');
$email = $oidc->requestUserInfo('email');

?>

<html>
<head>
    <title>Example OpenID Connect client</title>
</head>
<body>
<p>
Hello <?php echo $name . ' (' . $email . ')'; ?>
</p>
<p><a href="https://tcblsso.ilabt.iminds.be/tcbl/test/openidconnect/">Back</a>

</body>
</html>

```

This client library follows the [Authorization Code Flow](http://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth), which is summarized as:

1. Client prepares an Authentication Request containing the desired request parameters.
1. Client sends the request to the Authorization Server.
1. Authorization Server Authenticates the End-User.
1. Authorization Server obtains End-User Consent/Authorization.
1. Authorization Server sends the End-User back to the Client with an Authorization Code.
1. Client requests a response using the Authorization Code at the Token Endpoint.
1. Client receives a response that contains an ID Token and Access Token in the response body.
1. Client validates the ID token and retrieves the End-User's Subject Identifier.
