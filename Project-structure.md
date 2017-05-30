## Project root

* `package.json`: Contains npm package informations
* `node_modules/`: Contains all npm packages that got installed via `npm install` command
* `gulpfile.js`: Gulp tasks for your taskrunner
* `.jshintrc`: Linting specifications for javascript
* `.gitignore`: Files to let GIT ignore
* `.gitmodules`: Installed Submodules via GIT are summarized in this file

## app/

This folder is the the application root for the DmD-Website. The structure of a kirby website is described in detail here: [Kirby-folder-structure](https://getkirby.com/docs/getting-started#kirby-s-folder-structure)

## dist/

The "dist" folder is for building a production-ready version of the DmD website. It is created automatically when you use the `$ npm run build` command. This will lead to an task execution that builds a new optimized version of the website.

After building the folder you can check it out on your localhost and check if everything is correct.
You should only ever upload files to the production page (via FTP) out of this folder.

Example:
You have changed some styling of the website via css. Now you want to publish the new changes on production. This is what your routine would look like.

* Use the terminal to run the command: `$ npm run build` to create a new build of the project
* Checkout the newly created version on your localhost (could be something like this: http://localhost/dmd-website/dist/)

* If everything looks nice and clean you can commit the results of your work and push them e.g. via a pull request to github.

* Now upload your changes via FTP to the production site on our server.

* Make sure that when you upload an changed css file, you also have to upload the newly generated `header.php` file. This file is located under: `dist/site/snippets/header.php`. You may wonder why you need to do that. If you take a look into the file you will see the line: `<?php echo css("assets/css/main-e73d65b3.css") ?>`. The id part of the file `-e73d65b3` is created by one of the tasks that you did run via `$ npm run build`. When you take a look into the css file folder located at `dist/assets/css/` you will see, that the corrosponding css file there has the same ID. This ID always changes when you change something in one of the .css files and thus it is a so called [Hash](https://de.wikipedia.org/wiki/Hashfunktion)).

* The same has to be done if you change the javascript files. Then you would have to upload the `footer.php` file located under `dist/site/snippets/footer.php`. along with your newly hashed javascript files from the asset folder.

## wiki/

That folder contains this wiki and is handled as a separate git repository. You can edit locally and push changes to github or edit it directly on github under the wiki tab.