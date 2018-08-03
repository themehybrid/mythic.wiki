Have you ever used the singleton pattern for a class?  Or a global variable?

Once you first start dipping your toe into object-oriented programming (OOP), you quickly run into a major problem with how WordPress theme/plugin system loads things up.  And, if you ever use core WP hooks, it introduces a new layer of issues.

Hybrid Core's container fixes a lot of that.

The container is a pretty powerful tool that allows you to add bindings that you can access later.  This tutorial is going to be a rundown on how you use it.

## Creating a new Application

When you first open up your `/app/bootstrap-app.php` file, you're introduced to this line of code:

```php
$mythic = new \Hybrid\Core\Application();
```

The `Application` class is a sub-class of `Hybrid\Container\Container`.

## Bindings 

Bindings allow you to bind objects or even arbitrary data to the container.

### Basic binding

You can add a basic binding by passing a class or interface name with a `Closure` for that implements the class:

```php
$mythic->bind( 'Mythic\Example', function() {

	return new Mythic\Example();
} );
```

### Binding instances 

Instances are shared objects. Whenever you add it to the container, you'll always get back the same instance when retrieving it later.

You can bind an existing object instance.  In the following, I'm just using a custom key/name and instantiating a new instance of the `Customize` class.

```php
$mythic->instance( 'mythic/customize', new \Mythic\Customize\Customize() );
```

You can also bind an instance of arbitrary data:

```php
$mythic->instance( 'mythic/version', '1.0.0' );
```

### Binding singletons

Like instances, singletons are also shared.  The difference is that singletons are lazily loaded -- not created until you first use it.

The following is example code from Mythic's `app/bootstrap-app.php` file that binds a singleton.

```php
$mythic->singleton( 'mythic/mix', function() {
	$file = get_theme_file_path( 'dist/mix-manifest.json' );

	return file_exists( $file ) ? json_decode( file_get_contents( $file ), true ) : null;
} );
```

### Binding aliases

Let's say you want to bind a long class name link `Mythic\Tools\Jump\Around` to the container.

```php
$mythic->bind( 'Mythic\Tools\Jump\Around', function() {

	return new Mythic\Tools\Jump\Around();
} );
```

If you want to access that from the container, you'll need to know the `Mythic\Tools\Jump\Around` name and reference it every time.  That's no good.  You can create an alias for that.

```php
$mythic->alias( 'Mythic\Tools\Jump\Around', 'jumparound' );
```

Then, you can access `jumparound` instead of the full name.

## Accessing Data

What if we need to access something like the `mythic/mix` binding that we added?  Hybrid Core has you covered with two different methods:

* `Hybrid\App` - Static class.
* `Hybrid\app()` - Function.

Here's how to access that binding with both methods:

```
$mix = Hybrid\App::get( 'mythic/mix' );

$mix = Hybrid\app( 'mythic/mix' );
```

## Automatic Dependency Injection 

The container can automatically resolve dependencies.  

### Basic dependency injection

Let's create a few example classes:

```php
namespace Mythic;

class ExampleA {

	__construct( ExampleB $b ) {}
}

class ExampleB {

	__construct( ExampleC $c ) {}
}

class ExampleC {}
```

Normally, you'd have to manually resolve these dependencies like so:

```php
$c = new ExampleC();
$b = new ExampleB( $c );
$a = new ExampleA( $b );
```

With just a few classes, that's not so bad.  However, with a large dependency tree, it gets messy quickly.  The container will automatically take care of that for you.

```php
$mythic->bind( 'Mythic\ExampleA', 'Mythic\ExampleA' );
```

### Dependency injection with contracts

When you get into using interfaces, it gets even better.  Let's use an example with interfaces.

```php
namespace Mythic;

class ExampleA extends ContractA {

	__construct( ExampleB $b ) {}
}

class ExampleB extends ContractB {

	__construct( ExampleC $c ) {}
}

class ExampleC extends ContractC {}
```

Here's how that might look in your code:

```php
$mythic->bind( ContractC::class, ExampleC::class );
$mythic->bind( ContractB::class, ExampleB::class );
$mythic->bind( ContractA::class, ExampleA::class );
```

Then, in the future, you can just switch out the concrete implementation without breaking the contract/interface.  And, you can do it in one place in your application's code.

## Service Providers 

Mythic intentionally doesn't use service providers.  This is because I didn't want to complicate the theme building process with another concept that might not be familiar to theme authors.  And, it's not something you need for the average theme.

However, when you get into more complex theme development, you'll likely want to use service providers to handle working with the container.

In this example, we'll use the existing `Customize` class and code from within Mythic to show you how to do it.

In `app/bootstrap-app.php`, you have this line of code to bind an instance of the customize class:

```php
$mythic->instance( 'mythic/customize', new \Mythic\Customize\Customize() )->boot();
```

What we want to do is replace that code with the following.

```php
$mythic->provider( 'Mythic\Customize\CustomizeProvider' );
```

That's going to call a new class that we'll need to create in a file named `app/customize/class-customize-provider.php`.

```php
namespace Mythic\Customize;

use Hybrid\Tools\ServiceProvider;

class CustomizeProvider extends ServiceProvider {

	public function register() {
		
		$this->app->singleton( 'mythic/customize', Customize::class );
	}

	public function boot() {
		
		$this->app->resolve( 'mythic/customize' )->boot();
	}
}
```

That seems like a lot of extra for replacing that single line of code, right?  Well, it can be.  However, the organization is much nicer when you have a lot of services that you need for your theme.  If just adding a few bindings, it's unnecessary.

The only things you really need to know about service provider classes are:

* `$this->app` refers back to the instance of the application.
* `register()` allows you to add any bindings.
* `boot()` lets you run any code you need when the app is booted (this is not needed if you don't need to boot anything).