The WpHelper class is where shortcuts for Wordpress helper functions can be found. 

**Example:**

`$lumenHelper = \App\Helpers\WpHelper::plugin('MyNamespace');`

`$wpHelper = $lumenHelper->wpHelper();`

`$wpHelper->addPluginLinks(array('<a target="_blank" href="http://bayareawebpro.com">Developer</a>'));`

`$wpHelper->addWidget(\App\Widgets\ExampleFrontEndWidget::class);`