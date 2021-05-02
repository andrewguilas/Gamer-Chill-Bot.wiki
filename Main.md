# Commands

## load \<extension\> - Loads a cog
### Parameters
| Extension | Default | Type | Description |
| - | - | - | - |
| Extension | | String | The cog that will be loaded. |
### Errors
| Name | Description | Possible Fix |
| - | - | - |
| ExtensionNotFound | The cog does not exist | Check cog name |
| ExtensionAlreadyLoaded | The cog is already loaded | Reload the cog to update |
| NoEntryPointError | The cog does not have code attached | Contact developer |
| ExtensionFailed | An error occurred when running the code | Contact developer |

## unload \<extension\> - Unloads a cog
### Parameters
| Extension | Default | Type | Description |
| - | - | - | - |
| Extension | | String | The cog that will be unloaded. |
### Errors
| Name | Description | Possible Fix |
| - | - | - |
| ExtensionNotFound | The cog does not exist | Check cog name |
| ExtensionNotLoaded | The cog is already unloaded | Load the cog to update |

## reload \<extension\> - Reloads a cog
### Parameters
| Extension | Default | Type | Description |
| - | - | - | - |
| Extension | | String | The cog that will be reloaded. |
### Errors
| Name | Description | Possible Fix |
| - | - | - |
| ExtensionNotLoaded | The cog is unloaded | Load the cog |
| ExtensionNotFound | The cog does not exist | Check cog name |
| NoEntryPointError | The cog does not have code attached | Contact developer |
| ExtensionFailed | An error occurred when running the code | Contact developer |

## update - Updates all cogs
### Errors
| Name | Description | Possible Fix |
| - | - | - |
| ExtensionNotLoaded | A cog is unloaded | Contact developer |
| ExtensionNotFound | A cog does not exist | Contact developer |
| NoEntryPointError | A cog does not have code attached | Contact developer |
| ExtensionFailed | An error occurred when running the code of a cog | Contact developer |

## Cogs
* acas
* bot
* default
* economy
* events
* fun
* leveling
* stocks
* vc