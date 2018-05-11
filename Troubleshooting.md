
###  Installation and Configuration
### 1. Error: During prerequisites check, the setup displays a message against particular component saying it is not installed or unavailable in the target system.
![](https://github.com/chrisjohn727/sample/blob/master/images/troubl%234.png)

Reason: Before you begin the installation process, the setup runs a prerequisites check in the target system to ensure that it meets all the requirements of the installation and configuration of Application Framework and GST Package. 
If a prerequisite does not exist in the target system, it will display the message saying” xyz component not installed/ enabled” etc. 
Resolution 
  * Double-click each message to learn more about the status of the current application in the target system.
  * Discard/close the installation process and install the missing component in the target system which failed the pre-requisite check-up.
  * Resume the installation process by using Setup file.

An example of failed pre-requisite checkup screen is shown below:
As per the message displayed in against each missing Rule, you can re-install the component before running the installation process.
![](https://github.com/chrisjohn727/sample/blob/master/images/troubl%231_1.png)

### 2. Error: “The database with the same name already exists in the system during installation.”
  Reason: The Platform application requires a successful database connectivity with SQL Express Server. It also needs a database with the same name as entered in the Create Platform Database input screen. The database with the same name is created after installation gets completed.

 In case you have already run the query in SQL server to generate the DB with the same name or the system already has a DB with the required name, you will receive the message as displayed below:
![](https://github.com/chrisjohn727/sample/blob/master/images/troubl%232.png)

Resolution: 
Resolution: You can do any of these:
1. Click “Yes” in the confirmation dialogue box for the data to be overridden.
1. The installation process will be resumed.
> NOTE In case the database is overridden, you may lose your old settings like, favorites, dashboards etc.
        -Or-
### 3. Go to the SQL server manager in the target system and delete the existing database.
1. Refresh the SQL server manager.
1. Resume the installation process.

3. Error: “ Incorrect Database Connection “
  Reason: The credentials for the database connection entered during Create Platform Database screen might be wrong. 
![](https://github.com/chrisjohn727/sample/blob/master/images/troubl%233.png)

Resolution:  
1. Click “OK” in the warning message.
1. Re-enter the DB User name and DB Password.
1. Make sure that you enter the correct user name and password for a successful database connectivity to proceed with the installation process.


### 4.	Error: “ Install IIS failed “
![](https://github.com/chrisjohn727/sample/blob/master/images/troubl%234.png)

Reason:  The IIS component is not installed properly in the target system or the Proxy server might not be enabled in the system.
Resolution: There could be two solutions to this problem.
1. Either you complete the installation process by clicking on “continue” button and then go back to the IIS server in the target application
1. Re-install the IIS component and enable the proxy server as explained in the installation guide
   Or
1. Stop the installation process, go back to the pre-requisite check-up step.
1. Select the Install IIS link in the Setup Step and complete the installation or IIS.
1. Once the IIS is installed and proxy server is enabled, resume the installation process till “Finish” step.