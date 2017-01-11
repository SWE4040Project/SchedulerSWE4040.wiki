1. A user is authenticated by entering a valid username and password as seen in the database table: `Employees`
2. This REST call is made via `https://localhost:8443/Scheduler/rest/login`  
a. The resource called is `ClockinResource.java` which follows the path `/login`  
b. If the username and password are correct, two cookies are set.  
c. Cookie 1: `Authorization` with     Path=/Scheduler, Secure, HttpOnly  
d. Cookie 2: 'xsrfToken` with    Path=/Scheduler  

