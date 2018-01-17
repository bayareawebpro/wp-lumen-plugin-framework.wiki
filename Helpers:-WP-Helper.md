The WpHelper class is where shortcuts for Wordpress helper functions can be found.  Use the "WordpressServiceProvider" to configure your Wordpress integrations.  See the included examples for How-To.

**Example:**

`$wpHelper->addPluginLinks(array(`

`'<a target="_blank" href="http://bayareawebpro.com">Developer</a>'`

`));`

`$wpHelper->addWidget(\App\Widgets\ExampleFrontEndWidget::class);`