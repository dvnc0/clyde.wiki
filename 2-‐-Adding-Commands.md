Adding commands is done with the `command` method of `Application`. This method takes a `Command_Object` as its argument but we can build one using the `Command` class.

## The `Command` Class

The `Command` class offers a number of helper methods to help create a `Command_Object`

|Method |Description |
|-------|------------|
|create |static helper that creates a new `Command_Object`  |
|about |Add help information |
|help |Add help information |
|action |A child of `Action_Base` or an anonymous function that is called when the command is used |
|arg |Add an argument object to the command |
|subscribe |Subscribe to an event, can be used to trigger hidden commands |
|hiddenCommand |Command is not shown in help output |
|save |Save the `Command_Object` |

## Creating a new command

Commands are added with the static helper method `Command::create([name])` and expect a string to be passed as the command name. This is the route of the command essentially. The additional methods can all be chained just like we did in the `Application` creation. Below is our sample application with some simple commands and an `Arg_Flag` arg added. You can also include the `Arg_Option` type, both of these will be covered in a later chapter.

```php
<?php
if (php_sapi_name() !== 'cli') {
    exit;
}

require_once __DIR__ . '/vendor/autoload.php';

use Clyde\Application;
use Clyde\Args\Arg_Flag;
use Clyde\Commands\Command;

Application::create('devtool')
    ->about('A small developer tool to help do some cool things')
    ->version('1.0.0')
    ->author('dvnc0')
    ->website('https://github.com/dvnc0')
    ->command(
		Command::create('encode <string>')
		->about('Encode the passed string with base64')
		->action(function($args) {
			print(base64_encode($args['string']) . "\n");
			exit(0);
		})
		->save()
	)
    ->command(
		Command::create('decode <string>')
		->about('Decode the passed string with base64')
		->arg(
			Arg_Flag::create('show_encoded')
				->help('Show the encoded value in the output.')
				->shortName('s')
				->setTo(true)
				->defaultValue(false)
				->save()
		)
		->action(function($args) {
			if ($args['show_encoded']) {
				print("Original value: {$args['string']}\n\n");
			}
			print(base64_decode($args['string']) . "\n");
			exit(0);
		})
		->save()
	)
    ->run();
```

### Hidden Commands
You can add a hidden command by using the `hiddenCommand` method and passing true. This will hide the command from the help output while still allowing it to be called directly or triggered with an event dispatch.

### Events
You can subscribe any command to an event by using the `subscribe` method and passing it a string name to subscribe to.

## Another approach to commands

It is possible to build commands and args in many ways here is another way below.

```php
<?php
if (php_sapi_name() !== 'cli') {
    exit;
}

require_once __DIR__ . '/vendor/autoload.php';

use Clyde\Application;
use Clyde\Args\Arg_Flag;
use Clyde\Commands\Command;

$show_encoded_arg = Arg_Flag::create('show_encoded')
	->help('Show the encoded value in the output.')
	->shortName('s')
	->setTo(true)
	->defaultValue(false)
	->save();

$encode_command = Command::create('encode <string>')
	->about('Encode the passed string with base64')
	->action(function($args) {
		print(base64_encode($args['string']) . "\n");
		exit(0);
	})
	->save();

$decode_command = Command::create('decode <string>')
	->about('Decode the passed string with base64')
	->arg($show_encoded_arg)
	->action(function($args) {
		if ($args['show_encoded']) {
			print("Original value: {$args['string']}\n\n");
		}
		print(base64_decode($args['string']) . "\n");
		exit(0);
	})
	->save();


Application::create('devtool')
    ->about('A small developer tool to help do some cool things')
    ->version('1.0.0')
    ->author('dvnc0')
    ->website('https://github.com/dvnc0')
    ->command($encode_command)
    ->command($decode_command)
    ->run();
```

You could also use a similar methodology using an MVP structured application with classes that return these objects into the main `Application`.
