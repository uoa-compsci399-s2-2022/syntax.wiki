# Authentication

next-auth relies on openid-client, which does not support HTTP proxies. If you're on a network which uses a corporate proxy, then a local connection will fail. [next-auth outlines a solution with a custom update](https://next-auth.js.org/tutorials/corporate-proxy).

# Database
### Connection Pooling
Due to RAM limits, there is only a finite number of connections a database can have at one time. Every function requires a connection to the database, and by default a serverless function will create a new connection. Prisma handles this at a surface level and keeps the connection limit down across functions. However, as the user base grows, so will this connection count. It is therefore not only recommended but a necessity to have a connection pooler as a middleman between users and the database in both a cloud or self-hosted instance. [Prisma offers its own data proxy](https://www.prisma.io/docs/data-platform/data-proxy), but it is easily self-hosted or managed on AWS.

### ORM Alternatives

Prisma ORM is very nice to work with when using relations. However, it lacks support for large projection and aggregation within MongoDB as it is still a young development. Often when searching for an issue or topic, a GitHub issue was found unanswered or terminally on the "Todo" list. Due to this, using a different provider, such as SupaBase or a homemade Mongoose ORM, may work better.

# Context/State APIs

Current implementation uses the React ``useContext`` hook in order to create a global state store. This is not the most efficient nor performant way to accomplish what we need. The better solution is to use something like Zustard or redux-toolkit.

# Editor

TipTap is a very advanced and customised editor. However, its use within server-side rendering is often problematic and causes more overhead to route certain extensions and node views. Since the editor prop emits an update on every ProseMirror transaction, there will be multiple re-renders, which may not be desirable in some cases. It is therefore recommended to dynamically import the editor.

# Collaboration

WebRTC is a peer-to-peer connection. It heavily depends on the peer connections and the ability to bypass any firewall which prevents peer connections. To circumvent these issues, an internally hosted signalling server or TURN server may help.

# PWA

## Compatibility 
The PWA view and sandbox is limited on some platforms due to restrictions set by vendors. An example is iOS, where the keyboard does not interact with the node view. This restricts the toolbar from showing on top of the keyboard.

## Updates
Updates do not naturally propagate to all installed clients, so logic must be applied in order to sync the PWA with the current live build of the web-app. Using [Workbox](https://github.com/shadowwalker/next-pwa#runtime-caching) to broadcast an update is the intended integration for this.

# Future Plans
* Note suggestions
* Offline support
* Guided tour for new users
* Note group improvements
  * Better shared note grouping
  * Ability to filter groups
* Cloud backups
* Shareable links/invite via links
* Information popups (file upload fail, rate limits, etc.)

