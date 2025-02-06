Previous: [[Home|Home]] | Next: [[Preparing The Web API|Preparing-The-Web-API]]

1. Create a new cluster. Select the **M0** plan so that you are never charged. You should never need more than 512MB of storage for this solution. Give the cluster a recognizable name, if you'd like. Make sure that **Automate security** is *enabled*, and **Preload sample dataset** is *disabled*. Select your desired provider and region, anything will do here. **A region closer to the center of the world, such as N. Virginia, Frankfurt, or Ireland is highly recommended, as that will afford the best average connection speeds across most users.**
![image](https://github.com/user-attachments/assets/287ad93b-b2ae-46bb-8c94-517ecb82ae44)
2. When prompted, create a database user. **name it something general, such as "admin", and save the password somewhere safe.** You're going to need it later.
3. Install MongoDB Compass and set it up. Inside of Compass, add a new connection using the provided connection string in the website.
4. Connect to your new cluster in Compass, and create a new Database. Call it "drm" in both fields.
5. You will be redirected to a new collection called "drm" inside of a database also called "drm". Back out to the database view, and create a new collection for each mod you would like to incorporate into this solution. When you have created at least one new collection, **delete the collection named "drm".**
6. Returning to the MongoDB website now, go to the **Database Access** tab in the left-hand side of the webpage. We are going to be making a normal user which can read from any database, but not write to any of them.
7. Click **Add New Database User.** Using **Password Authentication,** set the username to **user**, and allow MongoDB to autogenerate a secure password for you. **Copy this password and save it for later.** In **Database User Privileges,** select the **Built-in Role "Only read any database"**. Create the user.
8. In the left-hand side, go to **Network Access**, and select **Add IP Address**. Click the button labeled **Allow Access From Anywhere**, then add the entry. Now anyone can access the database from anywhere, given they have the correct credentials.


**This concludes the MongoDB database setup.**

Previous: [[Home|Home]] | Next: [[Preparing The Web API|Preparing-The-Web-API]]