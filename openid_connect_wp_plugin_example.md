# A Wordpress openid connect plugin example

This page illustrates how to configure an example Wordpress plugin found to work well: <https://github.com/daggerhart/openid-connect-generic>.

## Plugin settings - recommended

![daggerhart-plugin-config-page1](img/daggerhart-plugin-config-page1.png)
![daggerhart-plugin-config-page2](img/daggerhart-plugin-config-page2.png)
![daggerhart-plugin-config-page3](img/daggerhart-plugin-config-page3.png)
![daggerhart-plugin-config-page4](img/daggerhart-plugin-config-page4.png)

## Plugin settings - alternatives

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

## For reference: corresponding OpenID client settings at the gluu server

![gluu-openid-client-config-daggerhart-page1](img/gluu-openid-client-config-daggerhart-page1.png)
![gluu-openid-client-config-daggerhart-page2](img/gluu-openid-client-config-daggerhart-page2.png)
![gluu-openid-client-config-daggerhart-page3](img/gluu-openid-client-config-daggerhart-page3.png)
![gluu-openid-client-config-daggerhart-page4](img/gluu-openid-client-config-daggerhart-page4.png)