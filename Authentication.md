Authentication is enforced by a factory to be used in the resolve property of a route.

This factory is used on all routes that require authentication to visit successfully.

### Factory: `enforceAuth`
1. Save the attempted route change as a session cookie (`intendedRoute`).
2. If there is no saved authentication, open a dialog with links to login to our authentication providers.
3. If there is a saved authentication, resolve the factory promise which allows the view and controller to load.

Authentication happens by a user clicking on a link taking the browser to an API URL which handles the authentication and the provider interactions.

### Route: `#/auth/:token`
- No view
- No controller
- Only a single resolve, `redirectToIntendedRoute`.

#### `redirectToIntendedRoute`
1. Saves the token from the route parameters to `crsToken` cookie, using `$cookies`.
2. Redirects the user to the route in the `intendedRoute` cooike, using $location.

### Interceptor: `authorizationInterceptor`
Sets the `Authorization` header to the token in the `crsToken` cookie.