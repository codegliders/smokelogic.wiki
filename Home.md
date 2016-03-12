Welcome to the smokelogic wiki!

### Install instructions:
Download repository

Create a virtualhost in your web server pointing documentRoot to the project /public folder.

Put database settings in the .env file in the root folder

Run migrations:
`php artisan migrate`

Activate register button in resources/views/auth/register.blade.php (remove html attr `disabled="true"`).

Access website/auth/register to register as a new user.

Enjoy!

![SmokeLogic screenshot](http://www.metamatic.it/wp-content/uploads/2015/11/Screenshot-from-2016-03-12-105904-300x298.png)