The purpose of this page is to outline the structure and implementation goals of a modular plugin system for the Webscale IRC bot. By allowing for dynamic module loading and unloading, we can support rapid development of a wide range of features without constant release and recompilation of the core application. 

## General Structure
The idea would be to have a core module that performs the basic tasks necessary to sustain interaction with one or many IRC servers and channels and expose state and input to dynamically loaded client modules that transform this domain into relevant output. A plugin module would need to expose a set of lifecycle callbacks with predictable names that may be invoked after dynamic loading by the core application [NOTE: this requires the `#[no_mangle]` flag].

The core application would scan a predictable (or configurable) directory location for "plugin modules" which are platform-specific dynamic libraries matching the aforementioned structure. Each plugin module should be loaded sequentially and registered by name with the internal plugin registry. This allows the application, and other plugins, to access functionality in a given plugin by name. The goal of this step is to index all of the available plugin modules and attempt to load them into the plugin registry. To begin, we scan all of the subdirectories of the configured `core.plugins.directory` location and for each of these directories we do the following:


* Scan the location for a platform-specific dynamic library file. If one is found, proceed to the next step. If many are found, accept the first value in the set. If none are found, add `{ _path_, Err(_reason_) }` to the plugin registry index where _reason_ is a proper `Error` describing why the plugin loading failed.
    
* Attempt to load the dynamic library using [libloading](http://nagisa.github.io/rust_libloading/libloading/index.html) and retrieve plugin description from the `description` callback defined therein. This description function should return a `PluginDescription` object defining the plugin name, version and the location of its initialization function [NOTE: It may be useful to include other debug information here, as well].

* Once the plugin module has been loaded and we have a reference to the plugin description, we can call the plugin module's `init` function passing a `Toml::Table` object representing the local configuration table of the plugin. This function is expected to return an object implementing the `Plugin` trait and the various lifecycle functions described therein. 

* Our final step is to associate this `Plugin` object by name in the plugin registry for easy retrieval and dynamic dispatch. An entry in this data structure takes the form `{ _name_, Plugin }`. We must also set the status of the plugin loading process in our registry index by adding a `{ _path_, Ok(PluginDescription) }` entry.

## Module Development

Module development is assisted by a set of macros and traits that may be used to define a compliant plugin that can be loaded by the core application. These types and utilities must be made available to the user through a separate `webscale_plugin` library crate that is also a dependency of the core application. This API will be versioned independently of the core application in order to provide plugin developers some degree of stable compatibility. This also requires the `PluginDescription` returned by the plugin to report the API version it was compiled against.


## Module Configuration
The application should support extensible configuration of both core functionality and that of plugins loaded after startup. The widely adopted TOML configuration language should allow for this. An example configuration file may look like this:

```toml
[core]
retries=5
reconnect=true

[core.plugins]
directory="plugins"

[[core.server]]
name="freenode"
host="irc.freenode.net"
port=6697

[[core.server]]
name="gamesurge"
host="irc.gamesurge.net"
port=6697

[plugin.wiki]
some_config="This is a config."
some_int=234
```