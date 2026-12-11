# Plugin OpenPub Base

This README documents whatever steps are necessary to get this plugin up and running.

## :bangbang: Please take notice :bangbang:

Since version 3.0.0 CMB2 is used instead of the metabox.io plugin.
Projects that have used earlier versions need to execute two commands from their terminal.
If these commands are not executed there is a potential loss of data inside the meta table for all connected openpub-items.

### Command 1: wp convert:highlighted

When using the metabox.io plugin the value of meta field '\_owc_openpub_highlighted_item' was '0' or '1'.
CMB2 saves this value as 'on' or does not save a value at all when the checkbox is unchecked.

### Command 2: wp convert:expiration-date

When using the metabox.io plugin the value of meta field '\_owc_openpub_expirationdate' was a date + time (2023-02-20 00:00).
CMB2 saves this value as a timestamp

## Requirements

The following plugins must be installed and active:

- [CMB2](https://wordpress.org/plugins/cmb2/)

Since version 4.0.0 Composer no longer installs CMB2 with this plugin, so the site has to require it itself.

## Installation

### For users

1. Download the latest release from [the releases page](https://github.com/OpenWebconcept/plugin-openpub-base/releases)
2. Unzip and move all files to the `/wp-content/plugins/openpub-base` directory.
3. Log into the WordPress admin and activate the 'Yard | OpenPub Base' plugin through the 'plugins' menu
4. Go to the 'OpenPub instellingen' pagina in the left-hand menu to enter some of the required settings

### For developers

To contribute to this project, no dependencies are required. However, you will need to download [Composer](https://getcomposer.org/) to run tests or create an optimized build of the plugin.

1. Clone this repository to your machine and/or WordPress installation
2. Optionally use Composer (`composer install`) to install the dev dependencies

To create an optimized and zipped build, run the `composer run package` command. This requires `Composer`, `rsync` and `zip` to run.

## Hooks

See [Hooks](/docs/hooks.md)

## REST API

See [REST API](/docs/restapi.md)

## Running tests

To run the Unit tests go to a command-line.

```sh
# 1. go into the plugin directory
cd <path>

# 2. install the composer deps
composer install

# 3. run the tests
phpunit
```

You can run code coverage reports with the command below:

```sh
phpunit --coverage-html ./tests/coverage
```

## Shared environments

If the OpenPub environment is shared by multiple websites and it is required to configure the websites where an openpub-item should be displayed on, follow the steps below:

### Step 1

Go to the 'OpenPub instellingen pagina' in the left-hand menu and look for the setting 'Show on'. Check the checkbox. When this setting is enabled this plugin creates a taxonomy 'Show on'.

### Step 2

Add terms to the taxonomy so the terms can be used in the editor of an openpub-item.

### Step 3

This plugin adds a select element to the editor of an openpub-item. Look for the select beneath the heading 'External' and select the websites you want this item to be displayed on.

The selected websites are now able to make requests to the items endpoint and only retrieve openpub-items which are intended for the selected website. Example url: https://url/wp-json/owc/openpub/v1/items?source={blog_slug}

## Translations

All of the descriptions, labels and names inside this plugin can be translated since they are controlled by gettext methods. You can find the .pot file at in the languages directory.

> Be careful not to put the translation files in a location which can be overwritten by a subsequent update of the plugin, theme or WordPress core.

Use your own preferred way of translating .pot files, however if this is your first time doing translations within WordPress, we recommend you use the [Loco Translate plugin](https://wordpress.org/plugins/loco-translate/) which is a great tool for translating WordPress plugins.

## Contributing

You're welcome to contribute or suggest improvements to this plugin.
When you submit a pull request, please make sure all the tests pass.

Want to contribute but have no idea what to begin with? Take a look at the coverage reports to see where more coverage can be obtained.

## Questions

You can ask technical questions at the [GitHub issues](https://github.com/OpenWebconcept/plugin-openpub-base/issues) page. For general questions about the Open Webconcept we ask you get in touch with us via the [Open Webconcept website](https://openwebconcept.nl/contact/).
