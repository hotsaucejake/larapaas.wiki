We need to be able to restrict what emails can login with this service.  Currently, any user with access to the Azure Portal can login.

> app/Http/Controllers/Auth/RegisterController.php
````php
    /**
     * Get a validator for an incoming registration request.
     *
     * @param  array  $data
     * @return \Illuminate\Contracts\Validation\Validator
     */
    protected function validator(array $data)
    {
        return Validator::make($data, [
            // pass through AppServiceProvider to validate eligible domains
            'email' => 'required|email_domain:' . $data['email'] . '|max:255|unique:users',
            'password' => 'required|min:6|confirmed',
        ]);
    }
    /**
     * Create a new user instance after a valid registration.
     *
     * @param  array  $data
     * @return User
     */
    protected function create(array $data)
    {
        return User::create([
            'email' => $data['email'],
            'password' => bcrypt($data['password']),
        ]);
    }
````

> app/Providers/AppServiceProvider.php
````php
    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot()
    {
         // allow registration from particular domains
         \Validator::extend('email_domain', function($attribute, $value, $parameters, $validator) {
              $allowedEmailDomains = ['corus360.com', 'resqdr.com'];
              return in_array( explode('@', $parameters[0])[1] , $allowedEmailDomains);
         });
    }
````