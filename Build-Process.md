This theme utilizes [Laravel Mix](https://laravel.com/docs/5.6/mix) for most of the build process with the theme.

Laravel Mix is a layer built on top of Webpack that makes defining your build process much easier than attempting to write out a custom `webpack.config.js` configuration file.  It simplifies most of the complexity while still allowing you to define custom Webpack config options for more advanced uses.

You may configure the build process to your liking by editing `webpack.mix.js`.

The following is a list of commands you can run from the command line:

```bash
# Builds the entire theme ready for packaging for output.
#npm run build

# Processes all of your assets for a development environment.
npm run dev

# Processes all of your assets for a production environment.
npm run prod

# Watches for changes to any files and rebuilds for a development environment.
npm run watch

# Watches for changes to files and syncs with the browser using BrowserSync.
npm run hot

# Processes all of your assets for a production environment.
npm run build

# Lint JavaScript and/or SCSS files.
npm run lint
npm run lint:php
npm run lint:styles
npm run lint:scripts

# Auto-adds a textdomain and/or creates a POT file.
npm run i18n
npm run i18n:textdomain
npm run i18n:pot
```