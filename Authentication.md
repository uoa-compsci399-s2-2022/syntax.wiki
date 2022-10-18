# next-auth

Authentication Providers in NextAuth.js are OAuth definitions that allow users to sign in with their favorite preexisting logins. You can use any of the many predefined providers, or write your own custom OAuth configuration.
https://next-auth.js.org/configuration/providers/oauth

This is preferred over standard email:password management as we no longer have to worry about the safety of storing and transmitting sensitive data, aswell as offloading any personal updates to these third party services e.g. profile picture, name.

## OAuth providers 

Currently we implement the following providers:
* Google
  * Domain/Organization restrictions are possible such as disallowing any non ``@aucklanduni.ac.nz`` Gmail

it is possible to extend the SSO openId sign on to integrate within syntax https://next-auth.js.org/configuration/providers/oauth#using-a-custom-provider