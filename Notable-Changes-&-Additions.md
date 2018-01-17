Notable Changes that Differ from the Lumen base installation:

* **bootstrap/app.php** has been customized for wordpress. 
* **app/Helpers/LumenHelper** added to provide Lumen helper methods and add no-facade support.
* **app/Helpers/WpHelper** added to support wordpress actions, hooks and methods.
* **app/Helpers/TimezoneHelper** added to support timezones.
* **app/Helpers/DebugBarWordpressDbCollector** added to support wordpress queries.
* **app/Http/Middleware/Silence404s** added for wordpress route collision. 
* **app/Providers/AppServiceProvider** customized for wordpress and adds support for helpers. 
* **app/Providers/AuthServiceProvider** customized for wordpress user model auth. 
* **app/Providers/DebugbarServiceProvider** provided for basic usage (see DebugBarProvider). 
* **app/Traits/WpPageEnabled** provided for wordpress header meta title override. 

Updates will only add new methods as well as tweaks to these files.