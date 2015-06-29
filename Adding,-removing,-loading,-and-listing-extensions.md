Aquifer is a very pluggable tool, and allows extensions in the form of npm modules to be created and installed at will. The CLI contains a great set of tools that allow you to add, remove, re-load, and list extensions.

Extensions can add tools such as deployment options and coding standards sniffers to the CLI, and once each extension has been installed, it can be configured via the `aquifer.json` file at will. For documentation on configuring extensions, please refer to the documentation that is (or should be) available in the README file within each extension. 

## Installing extensions
When you have found an extension that you would like to install, make sure the extension is published to [npm](http://npmjs.org), and then run the following command:

`aquifer extension-add extension-npm-module-name`

Aquifer will download the npm module extension, and add it as a dependency in the `extensions` property in `aquifer.json`. Configurations for each extension should be added to the extension's property in `aquifer.json` as an object, like so:

```javascript
{
  "name": "test",
  "paths": {
    "make": "drupal.make",
    "settings": "settings",
    "builds": "builds/",
    "themes": {
      "root": "themes/",
      "contrib": "themes/contrib",
      "custom": "themes/custom"
    },
    "modules": {
      "root": "modules",
      "contrib": "modules/contrib",
      "custom": "modules/custom",
      "features": "modules/features"
    }
  },
  "extensions": {
    "aquifer-vagrant": { // This is the extension holding commands that should be configured.
      "deploy-vagrant": { // This is the command to which these configs belong.
        ip: "192.168.10.20", 
        hostname: "myWebsite.local"
      }
    }
  }
```