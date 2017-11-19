https://stackoverflow.com/questions/42718095/module-not-found-error-cant-resolve-gendir-app-app-module-ngfactory

***

6
down vote
Faced second part of this issue.

ERROR in ./src/main.ts
Can't resolve './$$_gendir/app/app.module.ngfactory'
Resolved it by updating angular/cli to 1.2.6 for angular 4

Remove node_modules folder
Update "@angular/cli": "1.0.4" to "@angular/cli": "1.2.6" in package.json under devDependencies
Run npm install
Then executing "ng build --prod" successfully generated the production build.

***

Use:

ng build --env=prod 
instead of:

ng build --prod