# Why Create an Alternate Account?

Winix's system limits users to a single active session per account. When the same account is used simultaneously on the Winix app and Homebridge, it can lead to being logged out from one of the sessions. An alternate account dedicated to Homebridge prevents this issue, ensuring stable operation without frequent authentication disruptions. 

_**Yes, this is an annoying and tedious one-time setup, but it is well worth not having to continually fix authentication issues.**_

# Step-by-Step Setup

## 1. Create an Alternate Winix Account

- **For Gmail Users:** You can create a new email address by appending `+homebridge` to your current Gmail address (e.g., `yourEmail+homebridge@gmail.com`). This modified email will still direct emails to your primary inbox.
- **For Non-Gmail Users:** If your email provider doesn't support the `+` feature, creating a completely new email address for Homebridge use is the way to go.

Make sure to log into the alternate Winix account at least once - this will ensure the account is properly set up with Winix.

## 2. Share Your Devices

Each of your Winix devices must be shared individually with your new alternate account to allow control through Homebridge.

1. Log in to your **main** Winix account on the app
2. _**For each**_ Winix device:
    1. Navigate to the `Device Setting` tile
    2. Select the `Device Sharing` option
    3. Enter the alternate account's email and press `Add User`

<img width="200" alt="device setting" src="https://github.com/regaw-leinad/homebridge-winix-purifiers/assets/395354/a073f0e5-a802-43a7-8c96-e3bba85d82d1">&nbsp;
<img width="250" alt="share" src="https://github.com/regaw-leinad/homebridge-winix-purifiers/assets/395354/1b1bd50f-073a-4994-931f-0508f4a0a033">&nbsp;
<img width="250" alt="add user" src="https://github.com/regaw-leinad/homebridge-winix-purifiers/assets/395354/0dd45b01-122c-4b1f-b6f9-1099b13756b0">

#### Getting the "User is Not Registered" error?

Log back into your alternate Winix account on the app, then start over at the beginning of [Step 2](#2-share-your-devices)

## 3. Link your Alternate Account with the Plugin

Finally, when configuring the plugin in Homebridge, use your alternate account's credentials to login. This setup ensures that your devices remain connected and functional within Homebridge without interfering with your use of the Winix app with your main account.

<img width="600" alt="Screenshot 2024-02-03 at 8 25 35 PM" src="https://github.com/regaw-leinad/homebridge-winix-purifiers/assets/395354/8948fd4e-c974-4c12-8255-0a9f1e8fac26">

# Important Notes

- **Device Sharing Must Be Done for Each Device**: It's crucial to share each device individually to ensure they are all controllable via Homebridge.
- **Acknowledging the Setup Process**: While setting up an alternate account and sharing each device might seem tedious, it's a necessary step to avoid authentication issues and ensure the smooth operation of the Homebridge plugin.