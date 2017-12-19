# A Wordpress openid connect plugin example

This page illustrates how to configure an example Wordpress plugin found to work well: <https://github.com/daggerhart/openid-connect-generic>.

## The sequence

### Step 1: Set up your platform

Set up Wordpress on a server and make sure to serve it over **https**.

### Step 2: Find an OpenID Connect RP library or plugin

**Not** from `Wordpress admin pages / Plugins / Add new...`:
- Generic OpenID Connect version 1.0 from author shirounagi
- OpenID Connect Single Sign-On Plugin By Gluu version 3.x from author Gluu

**But** from on the internet: <https://github.com/daggerhart/openid-connect-generic>, installable from the zip file (3.2.0).

### Step 3: Discover the OpenID Connect Provider

As usual, <https://tcblsso.ilabt.iminds.be/.well-known/openid-configuration> .

Some plugin settings can be completed from the values of keys in the JSON contents of the OpenID configuration page above.

Overview of all plugin settings to set up initially:

| Plugin setting name           | Value                                       | Comment                                          |
| ----------------------------- | ------------------------------------------- | ------------------------------------------------ |
| Login Type                    | OpenID Connect button on login form         | **To be changed into "Auto Login - SSO" later**  |
| Client ID                     |                                             | To be completed later                            |
| Client Secret Key             |                                             | To be completed later                            |
| OpenID Scope                  | openid minimum                              | Space separated                                  |
| Login Endpoint URL            | (value of "authorization_endpoint" in JSON) |                                                  |
| Userinfo Endpoint URL         | (value of "userinfo_endpoint" in JSON)      |                                                  |
| Token Validation Endpoint URL | (value of "token_endpoint" in JSON)         | Not of "validate_token_endpoint"!                |
| End Session Endpoint URL      | (value of"end_session_endpoint" in JSON)    |                                                  |
| Identity Key                  | sub                                         |                                                  |
| Disable SSL Verify            | unchecked                                   |                                                  |
| HTTP Request Timeout          | 30                                          |                                                  |
| Nickname Key                  | sub                                         | Could be an other claim as well                  |
| Email Formatting              | {email}                                     |                                                  |
| Display Name Formatting       | {given_name} {family_name}                  | Space separated                                  |
| Identify with User Name       | unchecked                                   | Ensures identification with email                |
| Link Existing Users           | checked                                     | **To be changed into "unchecked" later**         |
| Redirect Back to Origin Page  |                                             | Set according to your own choice                 |
| Enforce Privacy               |                                             | Set according to your own choice                 |
| Alternate Redirect URI        | unchecked                                   | Our server supports the default                  |

### Step 4: Register your client

When contacting the TCBL Single Sign On server admin, provide your redirect URL; the plugin shows it on its setting page
in the notes below the `Save Changes` button.

The TCBL Single Sign On server admin will return you the values for plugin settings `Client ID` and  `Client Secret Key`.

### And then...

- Log in a first time using TCBL Single Sign on, via the `Login with OpenID Connect` button in Wordpress' modified login dialogue.
(Have a TCBL account with the same email address as your current local Wordpress admin account!)
- Modify plugin setting `Login Type` to `Auto Login - SSO` now, to hide Wordpress' modified login dialogue
and present the TCBL Single Sign On login screen immediately at any login attempt.
- Inform your current user base (if any) that they'll see a modified login dialogue and that they'll have to sign up with TCBL,
using the same email address of their Wordpress account.
With this same email address, the plugin can link the new TCBL accounts to existing local Wordpress accounts.
- When they've all done that, modify plugin setting `Link Existing Users` to `unchecked`.
 

## Plugin settings as screendumps - final values

![daggerhart-plugin-config-page1](img/daggerhart-plugin-config-page1.png)
![daggerhart-plugin-config-page2](img/daggerhart-plugin-config-page2.png)
![daggerhart-plugin-config-page3](img/daggerhart-plugin-config-page3.png)
![daggerhart-plugin-config-page4](img/daggerhart-plugin-config-page4.png)

## Plugin settings as screendumps - temporary alternatives

### Login type
***Login Type*** might be set to ***OpenID Connect button on login form*** **temporarily**, to allow the standard Wordpress login method, enabling non-SSO users to work for the time being, until they have created their SSO account.

![daggerhart-plugin-config-page1-button](img/daggerhart-plugin-config-page1-button.png)

But this is against the TCBL way of thinking: ***everybody has to use TCBL SSO***.

![daggerhart-plugin-login-button](img/daggerhart-plugin-login-button.png)
 
### Link Existing Users
***Link Existing Users*** might be ***enabled*** **temporarily**, so that already existing Wordpress accounts with the same email address as a SSO account, are linked.

![daggerhart-plugin-config-page3-link-existing-users](img/daggerhart-plugin-config-page3-link-existing-users.png)

This linking is permanent, so after every such user has logged in through SSO once, the setting can be disabled again. Existing users that are not linked, get the following error when they try to login using SSO:

![daggerhart-plugin-login-error-for-openid-connect-users-having-not-linked-local-wordpress-account](img/daggerhart-plugin-login-error-for-openid-connect-users-having-not-linked-local-wordpress-account.png)

And when they are logging out, they’ll suffer from a plugin bug:

![daggerhart-plugin-logout-error-for-local-wordpress-account-only-users](img/daggerhart-plugin-logout-error-for-local-wordpress-account-only-users.png)

## For information only - corresponding OpenID client settings at the gluu server as screendumps

![gluu-openid-client-config-daggerhart-page1](img/gluu-openid-client-config-daggerhart-page1.png)
![gluu-openid-client-config-daggerhart-page2](img/gluu-openid-client-config-daggerhart-page2.png)
![gluu-openid-client-config-daggerhart-page3](img/gluu-openid-client-config-daggerhart-page3.png)
![gluu-openid-client-config-daggerhart-page4](img/gluu-openid-client-config-daggerhart-page4.png)