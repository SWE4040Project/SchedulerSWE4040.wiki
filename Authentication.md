1. A user is authenticated by entering a valid username and password as seen in the database table: `Employees`
2. This REST call is made via `https://localhost:8443/Scheduler/rest/login`  
a. The resource called is `ClockinResource.java` which follows the path `/login`  
b. If the username and password are correct, two cookies are set.  
c. Cookie 1: `Authorization` with     Path=/Scheduler, Secure, HttpOnly  
d. Cookie 2: `xsrfToken` with    Path=/Scheduler  
3. Each page requires that both the `Authorization` and `xsrfToken` be set.  
a. The `Authorization` token is a JWT  
b. A JWT can be decoded via: https://jwt.io/  
c. A JWT can only be encoded with a private key that is securely stored on the server  
d. The JWT is checked if it is modified and if the `xsrfToken` matches
4. A filter (or prefilter) is set in the `WEB-INF/web.xml`. This is used to set paths that is they are accessed have to first run through the filter before being forwarded to their end destination.  
a. The filters are set on the `.jsp` pages and the `/rest` calls  
b. There are two filters: `AuthenticationFilter` and `AdminAuthenticationFilter`  
c. AuthenticationFilter: Only allows access if the `Authorization` and `xsrfToken` are valid.  
d. AdminAuthenticationFilter: Only allows access if `Authorization` and `xsrfToken` are valid and if the user has 'superAdmin' privileges