## [Installation](https://github.com/DigitalDesignIO/dmd-website/wiki/Installation)

## Dependencies

In order to run and build this project you need to install the following on your machine:

* A local server e.g. [Mamp](https://www.mamp.info/en/downloads/) or [Xampp](https://www.apachefriends.org/index.html) for development with PHP 5.6 or higher. I recommend PHP 7.0 for a big improvement in performance.
* [GIT](https://git-scm.com/)

## Getting started

1. If you know your way around Git you can clone this project into a project directory of your server. Make sure to have the '--recursive' flag set to not miss the git sub modules, required for this project to work.

```bash
 $ cd c://yourXampp/htdocs/folder
 $ git clone https://github.com/DigitalDesignIO/ddkirby.git --recursive
```

2. Get missing files: Because this repository is public you are missing some important files that are not committed to the repository (e.g. the User Database). Get in contact with Klemens Ehret or Andreas Lorer for further instructions.

3. Place the missing files like the following:
* 'license.php' into 'app/site/config/license.php'
* 'content/' into 'app/content/*'
* 'accounts/' into 'app/site/accounts/*'

4. If you've done everything right, you can fire up your webserver and visit the site at: `"http://localhost/someName/app"`

## The Panel

You can find the login for Kirby's admin interface at your `"http://localhost/someName/app/panel"`

## Documentation

<http://getkirby.com/docs>

## License

<a rel="license" href="http://creativecommons.org/licenses/by-nc-nd/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-nd/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-nd/4.0/">Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License</a>.
