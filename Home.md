Welcome to the **CoolPlugin** wiki!

The main goal of this Wiki is to show how to make Karma to run with Shopware Plugins, that run under ExtJs.

# What do we need
1. [Jasmine](https://jasmine.github.io/2.0/introduction.html) - to write the tests
2. [Karma Test Runner](https://karma-runner.github.io/1.0/index.html) - to run the tests
3. [npmJs](https://www.npmjs.com/) - to download all the plugins we need for the tests
4. [Shopware](https://en.shopware.com/) files - to copy the needed javascript files as libraries

# Setting up Tests & Karma

## Creating the testing folder

I prefer to create the testing folder under _views_ folder. Because form there you can have easily access to both backend and frontend views/.js files.

## Copy Shopware files

We will need some javascirt ExtJs and Shopware files in order to be loaded in the browser by Karma on init.
The folders can be found in the vendors. 
* In the **ExtJs** folder is exactly the folder from _engine/Library/ExtJs_
* In the **Shopware** folder is exactly the folder from _themes/Backend/ExtJs/backend/base_

## Karma.conf

Here I will discuss only the **files** parameter.
1. First we need to load the ext-all(-debug).js file
2. We need a bootstrap, to configure the Loader and to set how the rules to load the files
3. Load the ExtJs overrides, ExtJs components and Shopware components - they must be loaded in this order (more ore less)
4. Load src files of the plugin
5. Load Spec tests

# Run Karma with PHPStorm

1. Install Karma Plugin
2. Go to Run/Edit Configuration
3. Press + and choose Karma
4. Choose Karma.conf.js in the Project and setup the remaining options
5. Run