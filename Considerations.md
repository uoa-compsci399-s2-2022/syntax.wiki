# Database
### Connection Pooling
### Staging Middleware
### ORM Alternatives

# Context/State APIs

Current implementation uses the React ``useContext`` hook in order to create a global state store. This is not the most efficent nor performant way to accomplish what we need. The better solution is to use something like zustard or redux-toolkit.

# Editor

TipTap is a very advanced and customized editor, however the use within a server-side-rendering is often problematic and causes more overhead to route certain extensions and node views. Since the editor prop emits and update on every prose mirror transaction, you will have multiple re-renders which may not be desirable in some cases, so its recommended to dynamically import the editor.

# Collaboration



# PWA

### Compatibility 
The pwa view and sandbox is limited on some platforms due to restrictions set by vendors. An example of this IOS where the keyboard does not interact with the node view restricting the toolbar from showing on top of the keyboard.

### Updates
Updates do not naturally propagate to all installed clients, so logic must be applied in order to sync the PWA with the current live build of the web-app. Using [Workbox](https://github.com/shadowwalker/next-pwa#runtime-caching) to broadcast an update is the intended integration for this.

