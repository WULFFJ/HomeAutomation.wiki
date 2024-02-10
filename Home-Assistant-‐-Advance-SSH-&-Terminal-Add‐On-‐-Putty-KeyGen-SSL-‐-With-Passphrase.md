This is a simple solution to save headache to people frustrated
with the lack of documentation being thorough for Home Assistant
and the Advanced SSH & Terminal Addon.  This generates a useable
key to access SSH reliably and more securely.  

# Generating the keys:

1. In the Putty KeyGen application make sure edDsa is selected at the bottom
2. Generate the key pair
3. Enter passphrase
4. Confirm passphrase
5. Save Public Key - I did this twice once as is and another I added
    ".pub" on to the end of the file name.
6. Save Client Key - Save this and name it what you like

<img width="453" alt="puttykeygenedit" src="https://github.com/WULFFJ/HomeAutomation/assets/78693214/93d877e9-6927-4912-8cc8-31a019ffcfaf">


# Adding the key to Advance SSH & Terminal:

1. Replace the key that is currently put in the configuration.
2. Place the key from PuttyGen into the Authorized Key field
  (the .pub file) added from #5 previous step).

<img width="490" alt="image" src="https://github.com/WULFFJ/HomeAutomation/assets/78693214/917f4d81-506f-4ad4-9d9b-78f461ff4f53">



# Using the keys to login:

1. Put your IP address in under connection
2. Depending if you switched to another port for this Add-on (I did):
    Enter your port # here
3. Go to Connections > SSH > Auth > Credentials
4. Add the client key you generated
5. Go to Connection > Data 
6. Enter your username that you setup in the Advance SSH & Terminal (Home Assistant)
    Do not use your regular Linux or other SSL username.

<img width="490" alt="Screenshot 2024-02-10 104403" src="https://github.com/WULFFJ/HomeAutomation/assets/78693214/84b54752-ace1-45ff-9e89-52a16f7bf7ad">






