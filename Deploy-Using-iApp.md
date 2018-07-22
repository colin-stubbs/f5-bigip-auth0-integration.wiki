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

You should configure the "Advanced Resources Assignment" policy agent and assign what you want to achieve via the policy. By default it's not configured to assign anything.

> ![Advanced Resources Assignment Not Configured](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_policy_assign_resources_1.png)

Assign a webtop and a webtop link at minimum for testing.

> ![Advanced Resources Assignment Not Configured](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_policy_assign_resources_2.png)

# Resulting iApp

> ![iApp Policy](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_instance_resulting_policy.png)

> ![iApp Policy Flow](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/iapp_instance_resulting_policy_flow.png)

# Associate iApp Built Policy with HTTP Virtual

![Manual Virtual Server Configuration](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/virtual_server_manual_configuration.png)

# Deploy HTTP Applications iApp

> ![F5 HTTP Applications iApp Configuration](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/f5_http_applications_iapp.png)

# So what does this actually look like ?

As soon as the client browser hits the APM virtual server, it will receive a response setting the standard APM cookies, and receive a redirect to the Auth0 authorization page.

> ![Webtop Login Screen 1](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/apm_native_app_screen_1a.png)

If the client browser has already logged into Auth0 previously, e.g. cookies still in browser cache, their username may be pre-filled and no password may be required.

> ![Webtop Login Screen 1](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/apm_native_app_screen_1b.png)

If you've configured Auth0 with rules, using social login or another connection to complete authentication, Auth0 will send the client browser through that process. I'm using Duo as below.

> ![Webtop Login Screen 1](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/apm_native_app_screen_2.png)

If you pass Auth0 and everything else the client browser is redirected to APM with an access token, the rest of the policy runs and if you've assigned a webtop and resources you'll get a webtop. If you've assigned a static pool you'll get the content from the pool.

> ![Webtop Login Screen 1](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/apm_native_app_screen_3.png)

Logout is the normal APM process at this point. To trigger logout on Auth0 you need to customise further to send the client to the Auth0 logout endpoint, e.g. read up on this here: [Auth0 Logout](https://auth0.com/docs/logout)

> ![Webtop Login Screen 1](https://github.com/colin-stubbs/f5-bigip-auth0-integration/raw/master/screenshots/apm_native_app_screen_4.png)
