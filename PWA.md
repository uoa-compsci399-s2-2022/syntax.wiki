# next-PWA

Progressive-web-apps are officially supported within Nextjs, with [next-pwa](https://github.com/shadowwalker/next-pwa) handling the zero-config solution.

A PWA allows for a cross-platform installable application with a central deployment source. This enables the possibility with offline caching to re-emit later on connection, or to serve a fully functional client dependent user experience.

# Installing the PWA

To install the web-app as a PWA, go to the live site (prod or dev) and a "install app" action button should appear within the url/search bar (this could be dependent on system as some mobile systems prompt the user to install rather than showing anything upfront to the user). Upon installing, opening the PWA will now create its own independent web window. 

Since the PWA is built from the current version, any additional updates will require a "rebuild" of any static elements that are cached.

note: Mangement of this webapp could be through your browser for actions such as reloading the service worker, or even uninstalling.

# Safari

IOS and Mac only allow the installation of a PWA through safari https://web.dev/learn/pwa/progressive-web-apps/#mobile-devices