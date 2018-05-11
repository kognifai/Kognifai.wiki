To download MS SQL Server 
1. Select “New SQL Server stand-alone installation” from SQL Server Installation Center.

> NOTE: The supported version for SQL server is 2008 R2 and above. You can also download the latest version of SQL server here:  

 https://www.microsoft.com/en-us/sql-server/sql-server-downloads
 
2. Use default setting and click Next until you get to the “Server Configuration” page.

   At the Server configuration page, you can check startup type of SQL Server Browser to be Automatic.

3. Click Next and at “Database Engine Configuration” step check “Mix Mode (SQL Server authentication and Windows authentication)”.

1. Enter password and click Next until the end of installation process.
![](https://github.com/chrisjohn727/sample/blob/master/images/DB_Engine.png)
5.	Open “SQL Server Configuration Manager” and go to Protocols for SQLEXPRESS (default SQL instance created by the previous step). Make sure that Named Pipes and TCP/IP protocols are enabled:
![](https://github.com/chrisjohn727/sample/blob/master/images/protocols.png)