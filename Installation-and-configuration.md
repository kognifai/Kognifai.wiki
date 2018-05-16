1. Go back to the installation and click **Next** till you reach **Application Selection**.
1. Select following options under **Publish Zone** and **Server Zone** from Application Selection section page:
* Create Platform Database
* Install IIS and IIS Modules  
* Install IIS
* Module Installer
* Platform Website

![](https://github.com/kognifai/Kognifai/blob/master/images/Application%20Selection_Setup.png)

3. Click **Next**.
1. On the next page “Install Kongsberg Module Installer”, enter the “http://localhost “ as Platform Base address and Application Server Base Address.
> NOTE: Make sure that you type same address “http://localhost” in both the fields as shown in the sample image below:
 
 ![](https://github.com/kognifai/Kognifai/blob/master/images/Crate%20Platform%20Database_Load%20Context.png)

5. Click **Next**.

1. The Next step is “Create Platform Database” where you need to enter database connection details:
  
> NOTE: Make sure that it should correspond to the installed instance of the SQL Server with user name and password. The database name will be created according to the name filled in DB Name in the textbox:

![](https://github.com/kognifai/Kognifai/blob/master/images/Create%20Platform%20Database_Setup.png)

The values shown in the image above are just the samples. It is not recommended to use the “sa” user. Make sure you enter the correct DB server name and its credentials as installed in your local system.

7. In the next step “Install Platform Website”, the database the fields should be same as provided in the previous two steps. You have to change only the Web site port number:

![](https://github.com/kognifai/Kognifai/blob/master/images/Install%20Platform%20Website_Setup.png)

8. Click **Next** and review the entered configurations.
1. Click **Finish** after a successful configuration.
1. Click **Install**.
1. If everything is ok, you will see the message “Installation finished successfully”.

![](https://github.com/kognifai/Kognifai/blob/master/images/Installation%20Finished%20Successfully_Message.png)