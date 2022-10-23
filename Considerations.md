# Authentication

next-auth relies on openid-client, which does not support HTTP proxys. If you're on a network which uses a corporate proxy, then a local connection will fail. [next-auth outlines a solution with a custom update](https://next-auth.js.org/tutorials/corporate-proxy)

# Database
### Connection Pooling
There is only a finite amount of connections a database can have at one time due to RAM limits. every function requires a connection to the database and by default a serverless function will create a new connection. Prisma handles this at a surface level and keep the connection limit down across functions. However, as the userbase grows, so will this connection count. It is not only recommended, but an almost necessity to have a connection pooler as a middleman between users and the database in both a cloud or self-hosted instance. [Prisma offers their own data proxy](https://www.prisma.io/docs/data-platform/data-proxy) but it is easily self-hosted or managed on AWS

### ORM Alternatives

Prisma is a very nice to work with ORM when using relations. It does however, lack support for large projection and aggregation within MongoDB as its still a young development. often times when searching for an issue or a topic, a GitHub issue was often found unanswered or terminally on the "Todo" list. Using a different provider such as SupaBase or a home-made mongoose ORM could work.

# Context/State APIs

Current implementation uses the React ``useContext`` hook in order to create a global state store. This is not the most efficient nor performant way to accomplish what we need. The better solution is to use something like Zustard or redux-toolkit.

# Editor

TipTap is a very advanced and customized editor, however the use within a server-side-rendering is often problematic and causes more overhead to route certain extensions and node views. Since the editor prop emits and update on every prose mirror transaction, you will have multiple re-renders which may not be desirable in some cases, so its recommended to dynamically import the editor.

# Collaboration

WebRTC is a peer-to-peer connection. It heavily depends on the peers connections and the ability to bypass any firewall which prevents peer connections. To circumvent these issues, An internally hosted signaling server or TURN server may be able to alleviate these issues.

# PWA

### Compatibility 
The pwa view and sandbox is limited on some platforms due to restrictions set by vendors. An example of this IOS where the keyboard does not interact with the node view restricting the toolbar from showing on top of the keyboard.

### Updates
Updates do not naturally propagate to all installed clients, so logic must be applied in order to sync the PWA with the current live build of the web-app. Using [Workbox](https://github.com/shadowwalker/next-pwa#runtime-caching) to broadcast an update is the intended integration for this.

