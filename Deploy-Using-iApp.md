# Deploy iApp

The iApp is the easiest way to get this working, it will create the following:
1. Server SSL profile for communicating with the Auth0 server (ensures correct operation with TLS SNI)
3. OAuth/OpenID Requests Requests
4. OAuth Provider
5. OAuth Server
6. JSON Web Token Definition

If directed it will also create an APM policy which utilises the above. The APM policy is intended for use when providing an APM webtop with resources. Hence the description of the application & API further down this page as being a webtop.

# Auth0 Configuration

You should configure an Auth0 native application similar to the below,

> ![Auth0 Application Configuration](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/auth0_settings_native_application.png)

For Auth0 to return a JSON Web Token (JWT) as the access token an audience must be specified that is NOT the Auth0 OpenID Connect UserInfo endpoint. You could use the Auth0 management API; however the JWT will then be usable against it which is not something you generally want.

You should configure an Auth0 customer API similar to the below describing your APM application, even if it's not technically an API,

> ![Auth0 API Configuration](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/auth0_settings_custom_api.png)

# iApp Connfiguration

Import the iApp template to BIG-IP,

> ![Import iApp](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/import_iapp.png)

And deploy a new instance of it, configured similarly to below,

> ![iApp Settings](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_instance_settings_example.png)

# Resulting iApp

> ![iApp Instance](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_instance_resulting_policy.png)

> ![iApp Instance](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_instance_resulting_policy_flow.png)

# Associate iApp Built Policy with HTTP Virtual

TBC

# Deploy HTTP Applications iApp

TBC
