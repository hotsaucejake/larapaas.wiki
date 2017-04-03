https://httpoz.github.io/roles/

## Composer

Run this command inside your terminal to add the package into your project.

````
composer require httpoz/roles
````

## Configuration

### Register the Roles Service Provider

Add the package to your application service providers in ````config/app.php```` file.

````php
'providers' => [

    /*
     * Laravel Framework Service Providers...
     */
    Illuminate\Foundation\Providers\ArtisanServiceProvider::class,
    Illuminate\Auth\AuthServiceProvider::class,
    ...

    /**
     * Package Service Providers...
     */
    HttpOz\Roles\RolesServiceProvider::class,

],
````

### Publish Config File And Migrations

Optimize Application

````
php artisan optimize
````

Publish the package config file and migrations to your application. Run this command inside your terminal.

````
php artisan vendor:publish --provider="HttpOz\Roles\RolesServiceProvider"
````

And also run migrations.

````
php artisan migrate
````

#### Enable HasRole Trait And Contract

Include ````HasRole```` trait and also implement ````HasRole```` contract inside your ````User```` model.

````php
use HttpOz\Roles\Traits\HasRole;
use HttpOz\Roles\Contracts\HasRole as HasRoleContract;

class User extends Authenticatable implements HasRoleContract
{
    use Notifiable, HasRole;
````


## Creating Roles

First we need to create the seeder file using ````php artisan````.

````
    php artisan make:seeder UserRolesSeeder
````

### Define roles in seeder file

In the seeder file we created above, which should be located at ````database\seeds\UserRolesSeeder.php````, we will define the roles in the ````run```` method.

````php
         \HttpOz\Roles\Models\Role::create([
            'name' => 'Super Admin',
            'slug' => 'super',
         ]);
         
         \HttpOz\Roles\Models\Role::create([
            'name' => 'Admin',
            'slug' => 'admin',
         ]);
         
         \HttpOz\Roles\Models\Role::create([
            'name' => 'Member',
            'slug' => 'member',
         ]);

         \HttpOz\Roles\Models\Role::create([
            'name' => 'Deactivated',
            'slug' => 'deactivated',
         ]);
````

### Seeding the created Roles

To be able to call the UserRolesSeeder when we run ````php artisan db:seed```` we need to add it to the run method in the ````database\seeds\DatabaseSeeder.php```` file.

````php
    $this->call(UserRolesSeeder::class);
````

When we run db:seed in php artisan the roles will be created in the database.

````php
    php artisan db:seed
````

## Middleware

This package comes with ````VerifyRole```` and ````VerifyGroup```` middleware. You must add them inside your ````app/Http/Kernel.php```` file.

````php
/**
 * The application's route middleware.
 *
 * @var array
 */
protected $routeMiddleware = [

    // ...

    'role' => \HttpOz\Roles\Middleware\VerifyRole::class,
    'group' => \HttpOz\Roles\Middleware\VerifyGroup::class,
];
````

Now you can easily protect your routes.

````php
$router->get('/example', [
    'as' => 'example',
    'middleware' => 'role:admin',
    'uses' => 'ExampleController@index',
]);

$router->get('/example', [
    'as' => 'example',
    'middleware' => 'group:application.managers',
    'uses' => 'ExampleController@index',
]);
````

It throws ````\HttpOz\Roles\Exceptions\RoleDeniedException```` or ````\HttpOz\Roles\Exceptions\GroupDeniedException```` exceptions if it goes wrong.

### Displaying Errors

Extending from the above, you can control the error page that your application users see when they try to open a page their role is not allowed to. This package already has a view bundled with it that should have been published to ````resources/views/vendor/roles/error.blade.php```` when you published the package. Simply add the below condition inside your ````app\Exceptions\Handler.php````'s render function

````php
/**
     * Render an exception into an HTTP response.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  \Exception  $exception
     * @return \Illuminate\Http\Response
     */
    public function render($request, Exception $exception)
    {
        if ($exception instanceof \HttpOz\Roles\Exceptions\RoleDeniedException || $exception instanceof \HttpOz\Roles\Exceptions\GroupDeniedException) {
            return response()->view('vendor.roles.error', compact('exception'), 403);
        }

        return parent::render($request, $exception);
    }
````