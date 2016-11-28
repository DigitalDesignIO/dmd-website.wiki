### Dependencies

In order to run and build this project you need to install the following on your machine:

* A local server e.g. [Mamp](https://www.mamp.info/en/downloads/) or [Xampp](https://www.apachefriends.org/index.html) for development with PHP 5.6 or higher. I recommend PHP 7.0 for a big improvement in performance.
* [GIT](https://git-scm.com/)
* For the automated build process of the website your machine needs [NodeJs](https://nodejs.org/en/) installed and be available in your `$path`. If you installed it successfully you should be able to type `node -v` in a terminal of your choice (e.g. cmd or Linux bash) and get the version number as output.


### Setting up the Server

1. If you know your way around Git you can clone this project into a project directory of your server. Make sure to have the '--recursive' flag set to not miss the git sub modules, required for this project to work.

```bash
 $ cd c://yourXampp/htdocs/dmd-website/
 $ git clone https://github.com/DigitalDesignIO/ddkirby.git . --recursive
```

2. Get missing files: Because this repository is public you are missing some important files that are not committed to the repository (e.g. the User Database). Get in contact with Klemens Ehret or Andreas Lorer for further instructions.

3. Place the missing files like the following:
  * 'license.php' into 'app/site/config/license.php'
  * 'content/' into 'app/content/*'
  * 'accounts/' into 'app/site/accounts/*'

4. If you've done everything right, you can fire up your webserver and visit the site at: `"http://localhost/dmd-website/app"`

### Installing the dependencies

When your server and Nodejs is setup you have to install the projects internal dependencies. Nodejs comes with an integrated package manager called `NPM`. You can compare this package manager to others for example `pip` in python or `apt-get` on Linux, `brew` on MacOS or `Composer` for PHP.

The dependencies for this project are listed in a json file called `package.json`. It is located in the root directory of the project. There you find an entry `devDependencies` which lists all the dependencies this project has. 
Now open a command prompt at the root of the project and type `npm install` to install all dependencies for this project on your local machine.

In chapter 3 you will be guided through the basics of how to further develop the site and how to use the [gulp taskrunner](https://gulpjs.com) to build the site ready for production.
