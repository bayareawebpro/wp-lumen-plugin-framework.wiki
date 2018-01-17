Notable Changes that Differ from the Lumen base installation:

* **bootstrap/app.php** has been customized for wordpress. 
* **app/Helpers/* ** added to support wordpress and add no-facade support.
* **app/Http/Middleware/Silence404s** added for wordpress. 
* **app/Providers/AppServiceProvider** customized for wordpress and adds support for helpers. 
* **app/Providers/AuthServiceProvider** customized for wordpress user model auth. 
* **app/Providers/DebugbarServiceProvider** provided for basic usage (see DebugBarProvider). 


Updates will only add new methods as well as tweaks to these files.