# It is maybe possible but it is NONSENCE !!!!!!!!!!!!!!!

# We have to prepare web API on server 

***

https://www.reddit.com/r/webdev/comments/407uva/how_do_i_connect_angularjs_to_a_sql_database/


Maybe we could use this
https://github.com/angular/angularfire2/blob/master/docs/rtdb/objects.md


***
You don’t. You can’t. Not directly, any way. Angular 2 is a client-side JavaScript framework. It only runs and executes code in a web browser and does not execute code on a database server (or even an application server). Like all JavaScript, Angular 2 also has no direct access to the local computer (with the exceptions of cookies, localStorage, and sessionStorage).

What you DO is make an AJAX call to a server-side program, running on an application server and written in any server-side language, that connects to the database and performs the operation, then returns a result to the client JavaScript. In Angular 2, you do that via the HTTP service.

***

https://stackoverflow.com/questions/31830232/is-it-possible-to-connect-mysql-db-using-angular-js-without-php-code


***

https://medium.com/craft-academy/connecting-an-api-to-an-angular-4-front-end-application-e0fc9ea33202


***
