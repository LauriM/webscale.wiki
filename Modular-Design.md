# Modular Design

The purpose of this page is to outline the structure and implementation goals of a modular plugin system for the Webscale IRC bot. By allowing for dynamic module loading and unloading, we can support rapid development of a wide range of features without constant release and recompilation of the core application. 

## General Structure
The idea would be to have a core module that performs the basic tasks necessary to sustain interaction with one or many IRC servers and channels and expose state and input to dynamically loaded client modules that transform this domain into relevant output. A plugin module would need to expose a set of lifecycle callbacks with predictable names that may be invoked after dynamic loading by the core application (Note: this requires the `#[no_mangle]` flag). 