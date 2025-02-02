Previous: [[Preparing The Web API|Preparing-The-Web-API]] | Next: [[Preparing The Frontend App|Preparing-The-Frontend-App]]

1. Set up your Heroku account to be **subscribed to an Eco dyno plan.** This will cost you $5 USD monthly and require a **credit card specifically** (Heroku does not allow you to connect a debit card or other means of payment), but provide you with **1000 Eco dyno hours** per month. Assuming you run no other web applications using this account, that equals **~41.67 days of runtime per month,** which is plenty of time.
2. Create a new app. Name it something recognizable, like "yourusername-drm". Choose your preferred common runtime location, ideally close to where you set your MongoDB cluster's region. Do not add the app to a pipeline.
3. When your app is created, go to **Settings**, and scroll down to the **Config Vars**, and reveal them. We will be adding three variables to your application through Heroku. We do this here because it is far more secure to store the following data here rather than directly in your source code, where anyone can see it.
* `ADMIN_USERNAME`: Make this your username, or something less obvious. Just don't make it something like "admin" or the same as your password.
* `ADMIN_PASSWORD`: Make this something you will be able to remember, but not easy to guess. Treat it like a password for a bank account.
* `MONGODB_URI`: Reuse the connection string you put in your MongoDB Compass application to remotely access your database here. **Be sure to add `drm` to the end of the connection string, so that it specifically links to the "drm" database you made when setting your database up.**
![image](https://github.com/user-attachments/assets/958ff7ce-1de4-4b23-8a40-3342ac6ed749)
4. Go to the **Deploy** tab, and by **Deployment method**, select **GitHub**. If you have not yet connected your GitHub account to Heroku, you will be prompted to do so here. Otherwise, you will see a search bar. Search for the name of your **forked DRM Manager repository**, and then connect it.
![image](https://github.com/user-attachments/assets/ee0afafb-62b5-41cd-ab3f-d99243b3e822)
5. In the **Automatic deploys** and **Manual deploy** sections that then appear, hit both **Enable Automatic Deploys** and **Deploy Branch.** The former will allow Heroku to automatically rebuild your app and restart it with your changes as you push them to your GitHub fork, and the latter will build it manually for its first launch. Assuming you did everything correctly leading up to this point, the application will build, start, and begin running with no problems.

**You have completed preparing your Heroku web app.**

Previous: [[Preparing The Web API|Preparing-The-Web-API]] | Next: [[Preparing The Frontend App|Preparing-The-Frontend-App]]
