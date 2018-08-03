The following is a step-by-step guide for installing and setting up the Mythic starter theme.

## Installing the theme

Themes belong in your `wp-content/themes` folder.  You can directly download and install the theme if you wish.  Or, you can use the command line to do so.

First, you must switch to the proper folder:

```bash
# Go to the themes folder.
cd wp-content/themes
```

Then, clone the theme:

```bash
# Clone the theme.
git clone -b master git@github.com:justintadlock/mythic.git <theme-name>
```

After that, you need to make sure that you're in the proper folder to follow the next steps:

```bash
# Go the <theme-name> folder.
cd theme-name
```

## Installing PHP dependencies

Mythic has the following dependencies, which must be installed for the theme to work:

* [Hybrid Core](https://github.com/justintadlock/hybrid-core).

That's why we need Composer. While still in the command line and at `wp-content/themes/theme-name`, type the following command:

```bash
composer install
```

## Installing Node dependencies

Mythic has many Node dependencies that it uses for the build process.  To install them, you can either use NPM or Yarn.

**NPM command:**

```bash
npm install
```

**Yarn command:**

```bash
yarn install
```

## Delete .git

At this point, you'll want to delete the `.git` folder in the theme that you just cloned.  That's going to point back to the Mythic repository, and you don't want that unless you're actually contributing back to the Mythic theme project.

You'll want to set up your own Git repository for version control.  This is now your theme project to build with as you wish.
