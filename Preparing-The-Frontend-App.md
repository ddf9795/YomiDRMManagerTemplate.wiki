Previous: [[Preparing Heroku|Preparing-Heroku]] | Next: [[Implementing Into Your Mods|Implementing-Into-Your-Mods]]

1. Import the `project.godot` file located in your forked repository's `frontend-app` folder, using your GodotSteam 3.5.1 editor launcher (which you should have, if you mod _Your Only Move Is HUSTLE_ in any capacity. Your editor should look something like this:
![image](https://github.com/user-attachments/assets/784ba0a0-94dc-46d9-8095-ca153217ca2f)
2. Open the script attached to the Main node. **Uncomment line 21, comment out line 22**, and **replace `[INSERT YOUR API URL HERE]` with the link to your Heroku web app.** Make sure to retain the `http`/`https` at the beginning, and append it with a `/` if it isn't already.
3. In the Scene View in the left-hand side, scroll down to the `AddLayer` node. Inside of it are two Panel child nodes, `SimpleEdit` and `AdvancedEdit`. These are two examples of the kinds of windows you may use for your own mods in this solution. **SimpleEdit** represents a simple implementation, where being in the whitelist at all counts as having all features, while **AdvancedEdit** represents an implementation where the user can have additional, optional premium features.
4. Duplicate the `SimpleEdit` or `AdvancedEdit` nodes for each mod you'd like to include in this solution, and in each, make sure to change the `Charname` inspector variable in the right-hand side to the name of the mod.

![image](https://github.com/user-attachments/assets/2cceb154-3e7e-4a4f-a811-fb1a53ca3783)

5. Navigate to the `CharSelectLayer` node, and open the `CharacterList` node. You will see an **"Items"** option appear in the top of the editor. **Open it.**
![image](https://github.com/user-attachments/assets/a0e20d84-c654-4a2e-b4f6-c201f79d2923)

6. In the window that appears, add an entry for each mod you'd like to include in this solution, making sure that the name in the `Text` field is the **same as the values you put in the Charname fields for the windows you made in Step 4.**
7. Save your changes and try running the application. Try to log in, add some test users, and make yourself comfortable in the interface. This will be where you do almost all of your maintaining work.

**You have completed configuring the Frontend App.**


Previous: [[Preparing Heroku|Preparing-Heroku]] | Next: [[Implementing Into Your Mods|Implementing-Into-Your-Mods]]