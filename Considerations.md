# Database
## Connection Pooling
## Staging Middleware
## ORM Alternatives

# Context/State APIs

# Editor

# Collaboration

# PWA

## Compatibility 
The pwa view and sandbox is limited on some platforms due to restrictions set by vendors. An example of this IOS where the keyboard does not interact with the node view restricting the toolbar from showing on top of the keyboard.

## Updates
Updates do not naturally propagate to all installed clients, so logic must be applied in order to sync the PWA with the current live build of the web-app. Using [Workbox](https://github.com/shadowwalker/next-pwa#runtime-caching) to broadcast an update is the intended integration for this.

