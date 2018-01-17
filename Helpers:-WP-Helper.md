The WpHelper class is where shortcuts for Wordpress helper functions can be found. 

**Example:**

`public function __construct(LumenHelper $helper){`

    `$this->helper = $helper;`

    `$this->wpHelper = $this->helper->wpHelper();`

`}`


`$this->wpHelper->addPluginLinks(array(`

`'<a target="_blank" href="http://bayareawebpro.com">Developer</a>'`

`));`

`$this->wpHelper->addWidget(\App\Widgets\ExampleFrontEndWidget::class);`