## Install Laravel

````
composer create-project --prefer-dist laravel/laravel .
````

Creates a new Laravel project in the current folder

## Create Database

Create a database and add it to the ````.env```` file.  Upload ````adminer.php```` to the ````public/```` folder and add it to ````.gitignore````.

## Register Azure App

Visit https://portal.azure.com/

Click on 'Azure Active Directory' > 'App registrations' > 'Add'

> Reply URLs

````
http://larapaas.corus360.com/auth/azure/callback
````

Generate a new key.  Add to ````.env```` file.
````
# https://portal.azure.com/
AZURE_KEY={Application ID}
AZURE_SECRET={Generated Key}
AZURE_REDIRECT_URI=http://larapaas.corus360.com/auth/azure/callback   
````

## Generate Authentication Scaffolding

````
php artisan make:auth
````

````
composer require laravel/socialite
composer require socialiteproviders/microsoft-azure
````
> config/app.php
````
'providers' => [
    // a whole bunch of providers
    // remove 'Laravel\Socialite\SocialiteServiceProvider',
    \SocialiteProviders\Manager\ServiceProvider::class, // add
];
````

Also, add the Socialite facade to the aliases array in your app configuration file:
````
'aliases' => [
    // a whole bunch of aliases
    'Socialite' => Laravel\Socialite\Facades\Socialite::class, // add
];

````

## Routes
 
> routes/web.php
````
Route::get('auth/azure', ['as' => 'auth/azure', 'uses' => 'Auth\LoginController@redirectToProvider']);
Route::get('auth/azure/callback', ['as' => 'auth/azure/callback', 'uses' => 'Auth\LoginController@handleProviderCallback']);
````

## User

> app/User.php
````
    protected $fillable = [
        'name', 'email', 'azure_id',
    ];
````

## Event Listener
> app/Providers/EventServiceProvider.php
````php
      protected $listen = [
        \SocialiteProviders\Manager\SocialiteWasCalled::class => [
            'SocialiteProviders\Azure\AzureExtendSocialite@handle',
        ],
      ];
````

## LoginController



## other steps

> LoginController.php

> EventServiceProvider.php