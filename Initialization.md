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

### DB Users Table
> database/migrations/*_create_users_table.php
````php
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');                   // name will be pulled from azure
            $table->string('email')->unique();        // users do need to provide email upon registration
            $table->string('password')->nullable();   // users can later set a password in case of azure failure
            $table->string('azure_id')->unique();     // initial registration
            $table->rememberToken();
            $table->timestamps();
        });
    }
````

````
php artisan migrate
````

### Routes
 
> routes/web.php
````
Route::get('auth/azure', ['as' => 'auth/azure', 'uses' => 'Auth\LoginController@redirectToProvider']);
Route::get('auth/azure/callback', ['as' => 'auth/azure/callback', 'uses' => 'Auth\LoginController@handleProviderCallback']);
````

### User

> app/User.php
````
    protected $fillable = [
        'name', 'email', 'azure_id',
    ];
````

### Event Listener
> app/Providers/EventServiceProvider.php
````php
      protected $listen = [
        \SocialiteProviders\Manager\SocialiteWasCalled::class => [
            'SocialiteProviders\Azure\AzureExtendSocialite@handle',
        ],
      ];
````

### LoginController

````php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Foundation\Auth\AuthenticatesUsers;
use Illuminate\Support\Facades\Redirect;
use Socialite;
use Auth;
use App\User;


class LoginController extends Controller
{
    /*
    |--------------------------------------------------------------------------
    | Login Controller
    |--------------------------------------------------------------------------
    |
    | This controller handles authenticating users for the application and
    | redirecting them to your home screen. The controller uses a trait
    | to conveniently provide its functionality to your applications.
    |
    */

    use AuthenticatesUsers;

    /**
     * Where to redirect users after login.
     *
     * @var string
     */
    protected $redirectTo = '/home';

    /**
     * Create a new controller instance.
     *
     * @return void
     */
    public function __construct()
    {
        $this->middleware('guest', ['except' => 'logout']);
    }

    public function redirectToProvider()
    {
         return Socialite::with('azure')->redirect();
    }

    public function handleProviderCallback()
    {
         try {

            $azureUser = Socialite::with('azure')->user();

         } catch (Exception $e){

            return redirect('auth/azure');

         }

         $authUser = $this->findOrCreateUser($azureUser);

         Auth::login($authUser, true);

         return redirect()->intended('home');

    }

    private function findOrCreateUser($user)
    {
         $authUser = User::where('azure_id', $user->id)->first();

         if($authUser){
            return $authUser;
         }

         return User::create([
            'name' => $user->name,
            'email' => $user->email,
            'azure_id' => $user->id,
         ]);
    }


}
````

## Edit Login Links
> resources/views/welcome.blade.php

Remove 'Register' link.  Change 'Login' link to ````auth/azure````.