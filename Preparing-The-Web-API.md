Previous: [[Preparing MongoDB|Preparing-MongoDB]] | Next: [[Preparing Heroku|Preparing-Heroku]]

1. If you have not already, fork this GitHub repository for personal use. Also install Git Bash on your machine if you haven't already.
2. Open Git Bash in your forked repository's root folder, and run the command `npm install`. This will install the necessary Node.js modules needed for your web app for local testing.
3. Open your fork's folder in your editor of choice. I will be using **VS Code,** but anything works. Navigate to the `web-api` folder.
4. Open the `models` folder. You will see two JavaScript files, `Simple.js` and `Advanced.js`. These files are functionally identical and exist as templates.
5. Create a new JavaScript file in this folder named after a mod you would like to implement into this solution, and copy over the full code from one of the template files. besure to rename the schema and model variables to your mod's name. **Repeat this process for as many mods as you plan to implement into this solution.**
6. Open `app.js`. We will be creating constants for all of the models we just made, and modifying two functions: `createModel` and `getModel`.
7. Comment out lines 5 and 6, and add new consts requiring the model files we just made below them. For example, if I was adding a character named Billy, it would look like this:
```js
// const Simple = require('./models/Simple.js')
// const Advanced = require('./models/Advanced.js')
const Billy = require('./models/Billy.js')
```

8. Go to the `createModel` and `getModel` functions, and comment out the "Simple" and "Advanced" cases in both. Create your own cases using the models we just added to the script. Continuing my example:
```js
function createModel(charname, data) {
  switch (charname) {
    // You'll need to add a new case for every model you add to the models/ folder
    //case 'Simple':
      //return new Simple(data)
    //case 'Advanced':
      //return new Advanced(data)
      case 'Billy':
        return new Billy(data)
  }
}

function getModel(charname) {
  switch (charname) {
    // You'll need to add a new case for every model you add to the models/ folder
    //case 'Simple':
      //return Simple
    //case 'Advanced':
      //return Advanced
      case: 'Billy':
        return Billy
  }
}
```

9. Commit these changes to your forked repository.

**You have completed the Web API setup.**

Previous: [[Preparing MongoDB|Preparing-MongoDB]] | Next: [[Preparing Heroku|Preparing-Heroku]]