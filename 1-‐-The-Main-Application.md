## Starting a Project

Let's get started building our demo application. We'll build a small application to help demonstrate the possible functionality of Clyde.

This example assumes you have installed Clyde using `composer require danc0/clyde` and have a PHP file named `devtool` in the project directory and a `templates/help.txt` file. The help file can be omitted and Clyde will use its default template, just remove the `helpTemplate` method from the example code.

## Creating an Application
Creating an Application is simple and has a few options you can add to help you along the way.

|Method |Description |
|-------|------------|
|create|Static method for creating an application|
|about|The about information used when creating the automatic help pages|
|version|The application version|
|author|The author information|
|website|Website for the application if any|
|helpTemplate|Override the built-in help template|
|command|Add a command to the application|

Most of these are pretty easy to understand so we'll just show some examples below.

```php
<?php
if (php_sapi_name() !== 'cli') {
    exit;
}

require_once __DIR__ . '/vendor/autoload.php';

use Clyde\Application;

Application::create('devtool')
    ->about('A small developer tool to help do some cool things')
    ->version('1.0.0')
    ->author('dvnc0')
    ->website('https://github.com/dvnc0')
    ->helpTemplate('templates/help.txt')
    ->run();
```

The above example sets up your basic application information and runs it. At this point, if you had the help file set up, you could run `php devtool help` and see the following output:

```
devtool
-----------------------------------------------
1.0.0 dvnc0 https://github.com/dvnc0

A small developer tool to help do some cool things

|Command  |Description                                 |
|---------|--------------------------------------------|
|version  |Prints the version information for devtool  |
```

Now you are ready to start adding commands.