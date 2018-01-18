You can add new config files to the config folder and use them in your plugin:

`<?php //Example Config for Assets, create: config/assets.php`

`return [`

    `'css' => [`

        `'bootstrap' => (object) [`

            `'handle' => 'lumen',`

            `'path' => 'resources/assets/build/example.css',`

            `'dependencies' => array(),`

            `'version' => '1.0.0',`

            `'media' => 'all'`

        `]`

    `]`

`];`


Get the config values:
$bootstrap = $lumenHelper->config()->get('css.bootstrap')


Example for replace hard-coded assets with a config (WordpressServiceProvider)
foreach($lumenHelper->config()->get('css') as $css){
    $this->wpHelper->enqueueStyle(
        $css->handle,
        $this->lumenHelper->asset($css->path),
        $css->dependencies,
        $css->version,
        $css->media
    );
}