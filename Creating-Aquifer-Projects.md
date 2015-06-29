Creating Aquifer projects is very simple, as Aquifer ships with an easy-to-use but highly configurable scaffolding tool.

## Using `aquifer create`
The Aquifer CLI has a `create` command, which, when run, will make a directory to your specification, and scaffold a drush make Drupal workflow in the folder. It takes one parameter, which should represent the machine name of your project. This command also allows you to pass in a config file that specifies how the project should be scaffolded. 

* `aquifer create --help` - returns helpful documentation.
* `aquifer create myWebsiteName` - Creates a folder called `myWebsiteName` in the current working directory, and scaffolds a drush make Drupal workflow inside.
* `aquifer create myWebsiteName --config /path/to/config.json` - Creates a folder called `myWebsiteName` in the current working directory, and uses the config.json to scaffold a drush make Drupal workflow inside.

## Passing in a config file
As mentioned previously, `aquifer create` accepts a `--config` or `-c` flag that takes a path to a config JSON file. When supplied, this JSON file will be used to scaffold the drush make work flow. This allows one to have complete control over the names of every folder or file within the project. Here's an example config.json file:

```javascript
{
  "name": "myCustomName",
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
  }
}
``` 