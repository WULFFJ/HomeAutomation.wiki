# Step 1 Generate Keys

1. Make sure edDsa is selected
2. Click generate
3. Enter passphrase
4. Re-enter passphrase
5. Save public key - add ".pub" to the filename
6. Save private key

<img width="453" alt="puttykeygenedit" src="https://github.com/WULFFJ/HomeAutomation/assets/78693214/44d990ea-25b0-4ac3-8f9f-2d3face46a64">

#Step 2 Edit Home Assistant Advance SSH & Terminal configuration

1. Copy the very top line in the image with the key information
2. Paste under the "AuthorizedKey:" item in the add-on configuration

<img width="453" alt="puttykeygenedit" src="https://github.com/WULFFJ/HomeAutomation/assets/78693214/9844e95b-de61-420a-ac91-b8b437e4c5d8">

#Step 3 Putty Login

1. In Putty client enter your ip and port
2. In Connection > Data add your username 
    (make sure you enter in lower case) from the 
    Home Assistant configuration for the Advanced SSH & Terminal Add-On
3. In Connection > SSH > Auth > Credentials click browse next
    to Private Key file for authentication and select your 
    private key you generated earlier.

Now you should be able to click "Open" at the bottom of the screen
and automatically be connected to the Add-On in Home Assistant.