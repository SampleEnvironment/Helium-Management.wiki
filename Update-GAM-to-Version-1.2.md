Here is an example showing how to update the database from the application. This example assumes that version control was installed as described [here](https://github.com/SampleEnvironment/Helium-Management/wiki/Update-for-Adding-Version-Control).

1. Before altering the database, make a backup! Below, as an example, it is assumed that you created a 'Backups' folder on your Desktop to store backups of the database.

    * Open the Command Prompt as an administrator
    * Enter the command `C:\Program Files\MySQL\MySQL Server 5.7\bin\mysqldump -u root -p helium > C:\Users\helium\Desktop\Backups\2024-06-24.sql` followed by the root password

2. In the Helium Management app, go to the 'Version Control' menu and and click on 'GAM Version Info' and check that the version 1.1 is installed. If not, return to [this page](https://github.com/SampleEnvironment/Helium-Management/wiki/Update-for-Adding-Version-Control) and perform the update.

    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/454f03eb-23b5-4394-a0c5-9d625e881100)

3. Download the `GAMupdate_ver1_2_from_ver_1_1_mysql_20230310.guf` file from the HZB cloud.

4. In the Helium Management app, go to the 'Version Control' menu and and click on 'GAM Update'. Click on the [Load GAM file] button, select the above file and load it. The window shows the SQL commands that will be applied to update the database:

    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/15a14963-0fea-43a4-a126-4f7c8fb951da)

5. Click on the [Apply] button to update the database. 

6. If an error occurred, look at its description reported in the last line of the history window. If the command was denied, you must grant appropriate privileges to the MySQL user declared in the Control Panel of the `Settings` menu:

    * Enter the command `C:\Program Files\MySQL\MySQL Server 5.7\bin>mysql -u root -p` followed by the password.
    * Enter the SQL command `SHOW GRANTS FOR helium;` to determine the privileges of user `helium`:

        ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/e34cf06b-dd46-4df0-8613-ecf57a28c01b)

    * As shown above, the user `helium` cannot alter the table gam_objectclass. So we enter the command `GRANT ALL ON helium.* TO helium;` to add privileges allowing to update the database and check the result with `SHOW GRANTS FOR HELIUM;`:

        ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/af1930a5-8aaf-4e18-813e-24a535cd4c92)

7. You can now return to the point 4 and update the database ;-)
    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/d6977ff2-38d2-420b-a587-bf8d6ee1583f)

8. Once the update completed, put back the appropriate grants to user helium with the commands:

    * `REVOKE ALL ON helium.* FROM helium;`
    * `GRANT DELETE, INSERT, SELECT, UPDATE ON helium.* TO helium;`
    * `SHOW GRANTS FOR helium;`

        ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/55bd759e-5385-44f5-b9fa-28ea0fda063a)
