# Authentication
We choosed [JSON Web Tokens](https://jwt.io/) to implement the authentication process. The [HMAC](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code) Authentication token holds the [User Model](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/user/model/user.ts) and is stored in the sessionStorage. 

# Authorization
Each REST-Request holds the above **JWT Auth token** in his header and is checked server side against his **User name** and **role**. Then authorization (check role and permissions) is processed by 3rd party library [rbac-a](https://www.npmjs.com/package/rbac-a) provided by our own [RbacService](https://github.com/marclabud/behandlungsjournal/blob/master/server/src/shared/service/rbac/rbac.service.ts).

For demonstration purpose and to save development time we implemented the Authorization process only for the the operation [UserComponent#getUsers](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/user/user.component.ts) resp. [UserController#getAllUsers](https://github.com/marclabud/behandlungsjournal/blob/master/server/src/controller/user.controller.ts).

To keep authorization process simple we just process server side checks (to avoid service access by entering direct URL) and clean the whole cache (localStorage holding Model data and sessionStorage holding auth token) after User has logged out.

