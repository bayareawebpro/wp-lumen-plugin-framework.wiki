Notable Changes that Differ from the Lumen base installation:

* bootstrap/app.php -> has been customized for wordpress. 
* app/Helpers/* -> has been added to support wordpress and add no-facade support.
* app/Http/Middleware/Silence404s.php -> has been added for wordpress. 
* app/Providers/AppServiceProvider.php -> has been customized for wordpress and adds support for helpers. 
* app/Providers/AuthServiceProvider.php -> has been customized for wordpress user model auth. 
* app/Providers/DebugbarServiceProvider.php -> has been provided for basic usage (see DebugBarProvider). 


Updates will only add new methods as well as tweaks to these files.