1. Once the Installation is completed,  go to Kongsberg Digital Application Framework installation directory and locate the **Platform** folder.

1. Open **Poseidon.Module.Installer.exe.config** in some text editor. Then change the value of key poseidon:defaultServerAddress to “http://localhost:8080”:
(Refer the image below)

![](https://github.com/kognifai/Kognifai/blob/master/images/Configuring%20Poseidon.Module.Installer.config%20file.png)

3. Now open the **Setup.exe** again and navigate to **Application Selection** page. 

4. Check **Components**, **Dashboards Client**, **Dashboards Instruments**, **Dashboards Service** and **External Library**. 
5. Click **Next** until you get to **Edit Dashboards Service Configuration** page and fill in connection string to the created database as follows. 

Here there is one more configuration – Service Bus Server Address. It should be the public IPv4 localhost address:

> Tip: The Public IPv4 local host address refers to the IP address of your local machine. You can find out the IP address of your local system using CLI or https://whatismyipaddress.com site.

![](https://github.com/kognifai/Kognifai/blob/master/images/Edit%20Dashboards%20Service%20configuration_Setup.png)

6. Click **Next** and Review the entered configurations.
7. Click **Finish**.
8. Click **Install**.
9. If everything is ok then you will see the message “Installation finished successfully”.

![](https://github.com/kognifai/Kognifai/blob/master/images/Installation%20finished%20successfully_Setup1.png)
