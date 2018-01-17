The LumenHelper class is where all the normal Laravel helpers can be found. 

WP Lumen Framework can instantiate multiple plugins at once, so Facades are disabled by default.
Instead, you can resolve your plugin's container using the helper class instead.

**Example:**

`$helper = \App\Helpers\LumenHelpers::plugin('MyNamespace');`

`$helper->cache()->get('myData');`


`$helper->app()->make('mySpecialClass');`