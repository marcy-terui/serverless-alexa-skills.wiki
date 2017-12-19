You should get the credentials for `Login with Amazon`. `Login with Amazon` is a OAuth2.0 single sign-on system using your Amazon.com account.

First, Log in to Amazon Developer Console.

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/developer_console.png)

Go to ` Login with Amazon` from `APPS & SERVICES` and create a new security profile at `Create a New Security Profile`.

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/create_security_profile.png)

Please enter each item freely.

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/security_profile_menu.png)

Go to `Web Settings` of the new security profile.

![](https://raw.githubusercontent.com/marcy-terui/serverless-alexa-skills/master/images/web_setting.png)

`Allowed Origins` can be empty. Enter `http://localhost:3000` in` Allowed Return URLs`. This port number can be changed with `serverless.yml`.

[f: id: FumblePerson: 20171213230810 p: plane]

Remember your `Client ID` and` Client Secret` of the new security profile. And you need `Vendor ID` too. Keep log in to Developer Console and check it at [here](https://developer.amazon.com/mycid.html).

This work is only once. If you use the same account, you can continue to use the same profile.
