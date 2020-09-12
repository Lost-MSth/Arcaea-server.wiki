# Server
## Run
1. Put the folder anywhere in the computer and open **setting.ini**. Set HOST to the local IP address and PORT to the port previously set in the redirection section of Charles (80 or 81 or 8080 is recommended). Be careful of port conflicts.
2. Open Charles and configure it correctly.
3. Click **run.bat** to run. Please do not click on the interface, in order to avoid the server stuck because of entering the selected state. (Press Enter to cancel the selection)  

It is no need to care about other information in the CMD window. If there is **Running on ...... (Press CTRL+C to quit)**, the server runs successfully.

## Initialize database
In the **database** folder, you can find a py file, which is the database initialization program. If you need to delete all user data, you can delete **arcaea_database.db** and then run **database_initialize.py**.

# Cilent
## Run
1. Make sure that the server starts first and that all configurations are correct. It may be due to the program design of the Arcaea. If the connection is not correct, the Arcaea will automatically switch the connection mode, ignoring the proxy and connect to the official API. (Restart Arcaea to solve it)
2. When the mobile phone and the server are in the same local area network, configure the mobile agent correctly, open the Arcaea, and the offline interface will appear for the first time. At this time, it is OK to register the account. (Enter email at will, which will not be recorded.)  

If the connection is successful, some information should appear in the CMD window of server.

## Data synchronization
- The server supports data synchronization and does not check the data. It is fully allowed to download data from the official server and upload it to the local server. Note that the upload will directly cover the best score sheet and there is no recent30 data, so the updated PTT will be inaccurate.
- Data download is also supported, but please do not synchronize the data to the official server. In case of banning your account, we are not responsible.
- Since the device number (**MopeMope**) is not recorded, it is necessary to select whether to upload or download data each time, and the synchronization of the score settlement interface will not be available.