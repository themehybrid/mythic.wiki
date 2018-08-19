This theme utilizes [Laravel Mix](https://laravel.com/docs/5.6/mix) for most of the build process with the theme.

Laravel Mix is a layer built on top of Webpack that makes defining your build process much easier than attempting to write out a custom `webpack.config.js` configuration file.  It simplifies most of the complexity while still allowing you to define custom Webpack config options for more advanced uses.

You may configure the build process to your liking by editing `webpack.mix.js`.

The following is a list of commands you can run from the command line:

```bash
# Builds the entire theme ready for packaging for output.
npm run build

# Processes all of your assets for a development environment.
npm run dev

# Processes all of your assets for a production environment.
npm run prod

# Watches for changes to any files and rebuilds for a development environment.
npm run watch

# Watches for changes to files and syncs with the browser using BrowserSync.
npm run hot

# Lint JavaScript and/or SCSS files.
npm run lint
npm run lint:php
npm run lint:styles
npm run lint:scripts

# Auto-adds a textdomain and/or creates a POT file.
npm run i18n
npm run i18n:textdomain
npm run i18n:pot

# Rename the theme, slugs, namespace and more.
npm run rename
```

## Preparing your theme for release

Whether you're going to upload to a site via FTP or create a ZIP to for users to download, you'll want to have all the files you need neatly packaged for production.  Mythic has the tools for this, but you'll want to follow a specific order to get everything right.

Before beginning, make sure to navigate to your theme folder via the command line to make sure you're in the right place.

```bash
cd path/to/wp-content/themes/your-theme
```

### Step 1: Composer production

You need to switch your Composer files to production, rather than development.  This will remove files that you don't need in a production environment.

```bash
composer install --no-dev
```

### Step 2: Build theme

The build process first runs through handling translations (auto-adding textdomains and creating a POT file).  Then, it runs your theme through the production build process, which will make it ready for use.

```bash
npm run build
```

### Step 3: Bundle

The bundle process will create a new folder in your theme named `/theme-slug` with all the files needed for distributing your theme.  You may edit which files are bundled via the `webpack.mix.js` file.

Run the following command to create your theme bundle:

```bash
npm run bundle
```

From this point, you can create a ZIP folder with the zipping utility on your computer or simply upload the files to a site.
