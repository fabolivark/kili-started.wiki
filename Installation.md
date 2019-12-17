## Installation process
### Dependencies
Kili's main dependence is a NodeJS script that manages a Docker-based stack. Thus, you will need to have [Docker](https://www.docker.com/products/docker-desktop) and [NodeJS LTS](https://nodejs.org/en/) installed.

For Docker installation, you can easily follow the step by step guide on their website. To download Docker, an [account](https://hub.docker.com/) is required.

Koombea uses [Laptop](https://github.com/thoughtbot/laptop) to set up the web-devs environment (NodeJS installation included), but you are free to use nvm or any other option available.

Once you confirm that NodeJS and Docker are installed, install [Pilothouse](https://github.com/Pilothouse-App), Kili's main dependence.
To install Pilothouse execute the command

     `npm install -g pilothouse`

### Set up Pilothouse project

Initialize the system using `pilothouse up`. The first time you start Pilothouse, your system will need to download the Docker containers, which may take quite a while, depending on the speed of your internet connection.

Local sites are by default located in the Sites directory of your user home directory, but you can [use a different location](https://github.com/Pilothouse-App/pilothouse/wiki/Configuring-Pilothouse-Settings) if you prefer.

Once the initial startup is complete, create a new local site by running `pilothouse create` %project_name%.

Pilothouse will ask you to define some configurations of the project. 

First, you will be asked about what type of site are you going to develop. Select `PHP`.

A Local domain to use will be required, by default pilothouse will use `%your_project_name%.dev`, but you are free to choose which domain you want to use.

Then, you have to select which version of PHP you want to use, the recommended one is the latest, it is important to use an LTS version.

Finally, say yes `y` to create a MySQL database, the project will be configured, your system password will be required and pilothouse will restart. Visit the configured domain, if everything went ok an Nginx 403 message will be displayed in the browser.

### Kili Boilerplate setup
The Pilothouse project created contains this structure.
     
     %YOUR_PROJECT_DIRECTORY%
     |
     |- config.yml
     |- htdocs

On the terminal, once you are inside the project go into htdocs directory with `cd htdocs`, then clone [Kili Boilerplate](https://github.com/fabolivar/kili-boilerplate) with `git clone https://github.com/fabolivar/kili-boilerplate .`

Install Kili's boilerplate dependencies with `pilothouse composer install`.
Open your favorite text editor and look for `.env`file. You will need to set it up.

    DB_NAME=database_name
    DB_USER=database_user
    DB_PASSWORD=database_password
    # DB_HOST=mysql
    # DB_PREFIX=wp_
    # AUTOMATIC_UPDATER_DISABLED=true
    # DISABLE_WP_CRON=false
    # DISALLOW_FILE_EDIT=true

    WP_ENV=development
    WP_HOME=https://example.dev
    WP_SITEURL=${WP_HOME}/wp

    # Generate salts: https://fabolivar.github.io/salts/
    AUTH_KEY='generateme'
    SECURE_AUTH_KEY='generateme'
    LOGGED_IN_KEY='generateme'
    NONCE_KEY='generateme'
    AUTH_SALT='generateme'
    SECURE_AUTH_SALT='generateme'
    LOGGED_IN_SALT='generateme'
    NONCE_SALT='generateme'

* Replace `DB_NAME` with your project name
* `DB_USER` and `DB_PASSWORD` with `root`
* Uncomment `DB_HOST` line
* change `WP_HOME`, set the selected domain on the installation process.
* [Generate salts](https://fabolivar.github.io/salts/), copy the information displayed and replace the default one present on `.env` file.

### Kili Framework & Start theme

Download [Kili Framework](https://github.com/koombea/kiliframework), unzip the file and paste the resulting directory on `htdocs/app/themes` on your project directory.

Repeat this process with [Kili started](https://github.com/fabolivark/kili-started).

Install the theme dependencies, in your terminal, go to `htdocs/app/themes/kili-started` and execute `yarn install`.
Once the installation is completed, build the theme with `yarn build`.

### Wordpress installation

Visit the project domain, Wordpress installation should now be displayed. Install it, set a username and password you can remember, it'll be necessary to access the website, you can set a weak password.

Once the Wordpress installation is completed you will be asked to log in. If some error messages are displayed on the login screen simply reload the page, then you will be able to enter.

### Finals setup steps
On Wordpress dashboard, go to `appearance -> themes` and activate Kili Started theme.
To have Kili fully working, some plugins will be required to be installed. go to `Plugins -> Kili Plugins`, install `Timber library`, `SVG support` and `TinyMCE Advanced`.
Kili doesn't support Guttenberg yet, so it's necessary to install the classic editor, to do that, go to `Add new` at `Plugins` section, Find, install and activate it.

Finally, ask the [owner](https://github.com/fabolivark) for the `Advance Custom Field Pro` plugin, once you have the zip file, upload, install and activate it.

You now have Wordpress and Kili Framework activate and ready to start developing


