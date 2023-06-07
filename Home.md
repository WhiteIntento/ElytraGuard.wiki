Wiki for ElytraGuard

Introduction:
_ElytraGuard is a plugin for Minecraft servers that provides an easy way to manage elytra usage. The plugin gives server administrators the ability to control the use of elytra in their server, including the ability to disable elytra fly, prevent players from using elytra, or remove elytra from the player's inventory._

Features:

* DISABLE_ELYTRA_FLY: An option to disable players from flying with the elytra.
* DISABLE_ELYTRA_USE: An option to prevent players from using the elytra.
* IF_USE_ELYTRA_REMOVE_FROM_INVENTORY: An option to remove the elytra from the player's inventory if they use it.

Permissions:


    elytraguard.elytrafly: This permission allows players to fly using the elytra. This permission will only work if it has been enabled from the plugin's config file. By default, only operators have this permission.

    elytraguard.use.elytra: This permission allows players to use the elytra without it being forbidden. Like the first permission, this will only work if it is enabled in the config file. The default is set to operators only.

    elytraguard.autoremoveelytra: This permission allows players to use the elytra without it being automatically removed from their inventory. Again, this permission will only work if it is enabled in the config file. The default is set to operators only.
    elytraguard.reload: This permission allow to reload plugin


Installation:

1. Download the plugin from the official resource page.
1. Install the plugin to your server's plugin folder.
1. Start your server and configure the plugin options to your desired settings in the configuration file.

Usage:

* Players with the permission removeelytra.elytrafly can fly with the elytra even if the DISABLE_ELYTRA_FLY option is set to true.
* Players with the permission removeelytra.use.elytra can use the elytra even if the DISABLE_ELYTRA_USE option is set to true.
* Players with the permission removeelytra.autoremoveelytra can use the elytra without having it removed from their inventory, even if the IF_USE_ELYTRA_REMOVE_FROM_INVENTORY option is set to true.

**Note: The plugin configuration options and permissions are only active if they are set to true in the configuration file.**