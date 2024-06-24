Here is an example showing how to update the database from the application. This example assumes that version control was installed as described [here](https://github.com/SampleEnvironment/Helium-Management/wiki/Update-for-Adding-Version-Control) and [updated to version 1.2](https://github.com/SampleEnvironment/Helium-Management/wiki/Update-GAM-Database-to-Version-1.2).

1. Before updating the database, make a backup! Below, as an example, it is assumed that you created a 'Backups' folder on your Desktop to store backups of the database.

    * Open the Command Prompt as an administrator
    * Navigate to the folder `C:\Program Files\MySQL\MySQL Server 5.7\bin`
    * Enter the command `mysqldump -u root -p helium > C:\Users\helium\Desktop\Backups\2024-06-24.sql` followed by the root password.

2. In the Helium Management app, go to the 'Version Control' menu and and click on 'GAM Version Info'. Check that the version 1.2 is installed.

    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/6104071f-d733-4b3b-93d9-7ec69a5e2059)

3. Still in the Helium Management app, go to the 'Settings' menu and click on 'Control Panel'. Note the username of the MySQL account accessing the database (`helium` in the screenshot shown below):

    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/81c2b05b-68ea-4627-8557-a730ef59a1f8)

4. Close the Helium Management app.

5. Return to the Command Prompt and grant the appropriate privileges to the MySQL account accessing the database:

    * Enter the command `mysql -u root -p` followed by the password.
    * Enter the SQL command `SHOW GRANTS FOR helium;` to determine the privileges of user `helium` (replace `helium` with the username noted before):

        ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/e34cf06b-dd46-4df0-8613-ecf57a28c01b)

    * The above privileges are insufficient to update the database. So enter the command `GRANT ALL ON helium.* TO helium;` to add all privileges and check the result with `SHOW GRANTS FOR HELIUM;`:

        ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/af1930a5-8aaf-4e18-813e-24a535cd4c92)


6. Download the `GAMupdate_ver1_3_from_ver_1_2_mysql_20230901.guf` file from the HZB cloud. Check that the SYSDATE() commands 3 and 4 are followed by parentheses.

7. Relaunch the Helium Management app. Go to the 'Version Control' menu and and click on 'GAM Update'. Click on the [Load GAM file] button, select the downloaded file and load it. The window shows the SQL commands that will be applied to update the database:

    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/2e2db212-7c1a-4200-9bd2-ed777d1ceacf)

8. Click on the [Apply] button to update the database. Then, go to the 'Version Control' menu and and click on 'GAM Version Info':

    ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/c45852f2-34a8-473b-8bbf-9f782e0e6096)

9. Close the Helium Management app.

10. The update being complete, put back the appropriate grants to user `helium` with the commands:

    * `REVOKE ALL ON helium.* FROM helium;`
    * `GRANT DELETE, INSERT, SELECT, UPDATE ON helium.* TO helium;`
    * `SHOW GRANTS FOR helium;`

        ![image](https://github.com/SampleEnvironment/Helium-Management/assets/7103032/55bd759e-5385-44f5-b9fa-28ea0fda063a)

10. Restart the MySQL server:

    * Press [Windows+R] to open the `Run` dialog
    * Type `services.msc` and press [Enter] to open the _Services_ window
    * In the _Services_ window, look for the _MySQL57_ service name, select it, and click the `Restart the service` button

11. Restart the Helium Management app.
