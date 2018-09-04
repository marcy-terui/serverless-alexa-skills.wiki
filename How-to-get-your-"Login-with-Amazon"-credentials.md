`Login with Amazon` is an OAuth2.0 single sign-on (SSO) system using your Amazon.com account.

To get your credentials, log in to the [Amazon Developer Console](https://developer.amazon.com/), go to `Login with Amazon` from `APPS & SERVICES`, and then `Create a New Security Profile`:

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/developer_console.png)

For following columns, you can enter whatever you like:

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/create_security_profile.png)

Go to the `Web Settings` of the new security profile:

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/security_profile_menu.png)

`Allowed Origins` can be empty. Enter `http://localhost:9090/cb` in` Allowed Return URLs`. This port number can be changed with `serverless.yml`, so if you want to change this, please do so:

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/web_setting.png)

Remember your `Client ID` and `Client Secret` of the new security profile, as well as `Vendor ID`. You can check your `Vendor ID` at [here](https://developer.amazon.com/mycid.html).

You only need to do this process once. You can continue to use the same credentials as long as you use the same account.
