
**Paradigm**: imperative, functional, object-oriented, procedural, reflective.

**Typing discipline**: Dynamic;
Weak (since version 7.0 - Gradual `declare(strict_types=1);`);
Implicit with optional explicit typing.

**PHP interpreter** implemented as a native web server **module**, a **daemon** or as a **Common Gateway Interface (CGI)** executable.

**PHP** has a direct module interface called **Server Application Programming Interface (SAPI)**, which is supported by many web servers including Apache HTTP Server, Microsoft IIS. Some other web servers, such as OmniHTTPd, support the Internet Server Application Programming Interface (ISAPI), which is a Microsoft's web server module interface. If PHP has no module support for a web server, it can always be used as a **Common Gateway Interface (CGI)** or **FastCGI** processor; in that case, the web server is configured to use PHP's CGI executable to process all requests to PHP files.

**PHP-FPM (FastCGI Process Manager)** is an alternative FastCGI implementation for PHP, bundled with the official PHP distribution since version 5.3.3. When compared to the older FastCGI implementation, it contains some additional features, mostly useful for heavily loaded web servers.

The configuration file (php.ini) is read when PHP starts up. For the server module versions of PHP, this happens only once when the web server is started. For the CGI and CLI versions, it happens on every invocation.

PHP 8 supports Just-in-time compilation (JIT).

## Features

List of key language features, full reference: [official PHP documentation](/https://www.php.net/manual/index.php).

- Classes and objects
    - Class Constants, Properties, Methods
    - Access Modifiers (Visibility): `public`, `protected`, `private`
    - Object inheritance and override
    - Magic Methods
    - Abstract class
    - Final class
    - Anonymous class
    - Interface
    - Trait
    - Static binding (or early binding) (`::`, `self::`)
    - Late binding (or dynamic binding) (`->`, `$this`)
    - Late static binding (`static::`)
- Namespaces
- References (`&`)
- Anonymous functions (closure), Arrow Functions
- Errors, Exceptions, Throwable
- Generators (`yield`)
- Attributes (`#[​Attribute]`)
- PHP Reflection API (see Dependency Injection (DI) design pattern)

#### Data types
Scalar types:
- `bool`
- `int`
- `float` (floating-point number, also called `double`)
- `string`

Compound types:
- `array`
- `object`
- `callable`
- `iterable`

Special types:
- `resource`
- `NULL`

#### Predefined variables
- `$php_errormsg` — The previous error message
- `$http_response_header` — HTTP response headers
- `$argc` — The number of arguments passed to script
- `$argv` — Array of arguments passed to script
- Superglobals (built-in variables that are always available in all scopes):
    - `$GLOBALS` — References all variables available in global scope
    - `$_SERVER` — Server and execution environment information
    - `$_GET` — HTTP GET variables
    - `$_POST` — HTTP POST variables
    - `$_FILES` — HTTP File Upload variables
    - `$_REQUEST` — HTTP Request variables
    - `$_SESSION` — Session variables
    - `$_ENV` — Environment variables
    - `$_COOKIE` — HTTP Cookies

#### Predefined exceptions
- `Exception`
- `ErrorException`
- `Error`
- `ArgumentCountError`
- `ArithmeticError`
- `AssertionError`
- `DivisionByZeroError`
- `CompileError`
- `ParseError`
- `TypeError`
- `ValueError`
- `UnhandledMatchError`

#### Predefined interfaces and classes
- `Traversable` — The Traversable interface
- `Iterator` — The Iterator interface
- `IteratorAggregate` — The IteratorAggregate interface
- `Throwable`
- `ArrayAccess` — The ArrayAccess interface
- `Serializable` — The Serializable interface
- `Closure` — The Closure class
- `Generator` — The Generator class
- `WeakReference` — The WeakReference class
- `WeakMap` — The WeakMap class
- `Stringable` — The Stringable interface

#### Supported protocols and wrappers
- `file://` — Accessing local filesystem
- `http://` — Accessing HTTP(s) URLs
- `ftp://` — Accessing FTP(s) URLs
- `php://` — Accessing various I/O streams
- `zlib://` — Compression Streams
- `data://` — Data (RFC 2397)
- `glob://` — Find pathnames matching pattern
- `phar://` — PHP Archive
- `ssh2://` — Secure Shell 2
- `rar://` — RAR
- `ogg://` — Audio streams
- `expect://` — Process Interaction Streams

#### Database extensions
Abstraction Layers:
- DBA — Database (dbm-style) Abstraction Layer
- ODBC — ODBC (Unified)
- PDO — PHP Data Objects

Vendor Specific Database Extensions:
- CUBRID
- dBase
- Firebird/InterBase
- FrontBase
- IBM DB2 — IBM DB2, Cloudscape and Apache Derby
- MongoDB — MongoDB driver
- MySQL — MySQL Drivers and Plugins
- OCI8 — Oracle OCI8
- PostgreSQL
- SQLite3
- SQLSRV — Microsoft SQL Server Driver for PHP

#### Image extensions
- Exif
- GD
- Gmagick
- ImageMagick


## PSR

PHP Standards Recommendations: [php-fig.org](/https://www.php-fig.org/)

#### Coding Style
**PSR-1**: Basic Coding Standard
~~**PSR-2**: Coding Style Guide~~ [deprecated]
**PSR-12**: Extended Coding Style Guide

#### Autoloading
~~**PSR-0**: Autoloading Standard~~ [deprecated]
**PSR-4**: Autoloading Standard (spl_autoload_register, namespacing, directory structure) (using by Composer)

#### Interfaces

**PSR-3**: Logger Interface
**PSR-6**: Caching Interface
**PSR-7**: HTTP Message Interfaces
**PSR-11**: Container Interface
**PSR-13**: Hypermedia Links
**PSR-14**: Event Dispatcher
**PSR-15**: HTTP Handlers
**PSR-16**: Simple Cache
**PSR-17**: HTTP Factories
**PSR-18**: HTTP Client


## Tools

#### Dependency Management
- [Composer](/https://getcomposer.org) — package and dependency manager.
- [Composer Installers](/https://github.com/composer/installers) — multi framework Composer library installer.
- [Packagist](/https://packagist.org) — PHP Package Repository.
- [Private Packagist](/https://packagist.com) — Composer package archive as a service for PHP.
- [Melody](/https://melody.sensiolabs.org) — tool to build one file Composer scripts.
- [Pickle](/https://github.com/FriendsOfPHP/pickle) — PHP extension installer.

#### Documentation
- [PHP Documentor](/https://www.phpdoc.org)
- [phpDox](/http://phpdox.de)
- [APIGen](/https://github.com/apigen/apigen)

#### Architectural
- [Design Patterns PHP](/https://github.com/domnikl/DesignPatternsPHP) — repository of software patterns implemented in PHP.

#### Configuration
- [PHP Dotenv](/https://github.com/vlucas/phpdotenv) — parse and load environment variables from `.env` files.

#### Frameworks
- [Laravel](/https://laravel.com)
- [Symfony](/https://symfony.com)
- [Laminas](/https://getlaminas.org)
- [CakePHP](/https://cakephp.org)
- [Phalcon](/https://phalcon.io) 
- [Spiral](/https://spiral.dev)
- [Yii2](/https://github.com/yiisoft/yii2)
- [Laravel-Zero](/https://laravel-zero.com)
- [Lumen](/https://lumen.laravel.com)
- [Mezzio](/https://getexpressive.org)
- [Slim](/https://www.slimframework.com)

#### Database
- [Doctrine](/https://www.doctrine-project.org)
- [Doctrine Extensions](/https://github.com/Atlantic18/DoctrineExtensions)
- [PHPMongo](/https://github.com/sokil/php-mongo)
- [PhpRedis](/https://github.com/phpredis/phpredis)
- [Predis](/https://github.com/predis/predis)
- [Laravel Eloquent](/https://github.com/illuminate/database)

#### Templating
- [Twig](/https://twig.symfony.com)
- [Smarty](/https://www.smarty.net)
- [Plates](/http://platesphp.com)
- [Blade](/https://laravel.com/docs/blade) (Laravel)
- [Volt](/https://docs.phalcon.io/4.0/en/volt) (Phalcon)

#### Content Management Systems (CMS)
- [Drupal](/https://www.drupal.org)
- [WordPress](/https://wordpress.org)
- [Joomla](/https://www.joomla.org)
- [Grav](/https://getgrav.org)
- [Magento](/https://magento.com)
- [1C-Bitrix](/https://www.1c-bitrix.ru)
- [OpenCart](/https://www.opencart.com)

#### Testing
- [PHPUnit](/https://github.com/sebastianbergmann/phpunit) — unit testing framework.
- [Alice](/https://github.com/nelmio/alice) — fixture generation library.
- [Behat](/https://github.com/Behat/Behat) — behaviour driven development (BDD) testing framework.
- [Codeception](/https://github.com/Codeception/Codeception) — full stack testing framework.
- [Pest](/https://github.com/pestphp/pest) — testing framework with a focus on simplicity.
- [Infection](/https://github.com/infection/infection) — mutation testing framework.
- [Mockery](/https://github.com/mockery/mockery) — object mocking framework.
- [Prophecy](/https://github.com/phpspec/prophecy) — object mocking framework.
- [Faker](/https://github.com/fakerphp/faker) — fake data generator library.
- [PHPT](/https://qa.php.net/write-test.php) — testing tool used by PHP itself.

#### Debugging and Profiling
- [Monolog](/https://github.com/Seldaek/monolog) — logging library.
- [Whoops](/https://github.com/filp/whoops) — error handler framework.
- [Symfony VarDumper](/https://github.com/symfony/var-dumper) — variable dumper component.
- [PHP Debug Bar](/http://phpdebugbar.com/) — debugging toolbar.
- [xDebug](/https://github.com/xdebug/xdebug) — debugging and profiling tool.
- [Kint](/https://github.com/kint-php/kint) — debugging and profiling tool.
- [PHPBench](/https://github.com/phpbench/phpbench) — benchmark library.
- [APM](/https://pecl.php.net/package/APM) — monitoring extension collecting errors and statistics into SQLite/MySQL/StatsD.

#### Code Quality
- [PHP Parser](/https://github.com/nikic/PHP-Parser) — static analyzer for PHP.
- [PHP CS Fixer](/https://github.com/FriendsOfPHP/PHP-CS-Fixer) — coding standards fixer library.
- [PHPStan](/https://github.com/phpstan/phpstan) — static analyzer for PHP.
- [PHP CodeSniffer](/https://github.com/squizlabs/PHP_CodeSniffer) — library that detects PHP, CSS and JS coding standard violations.
- [phan](/https://github.com/phan/phan) — static analyzer for PHP.
- [Psalm](/https://github.com/vimeo/psalm) — static analyzer for PHP.
- [Rector](/https://github.com/rectorphp/rector) — tool to upgrade and refactor code.


## Versions

List of key updates, for full changelog visit [official PHP documentation](/https://www.php.net/manual/index.php).

##### 7.0
- `Throwable` interface, updated error and exception handling
- Updated handling of indirect variables, properties, and methods
- updated `foreach` behavior
- Scalar type declarations
- Return type declarations
- `declare(strict_types=1);`
- Spaceship operator (`<=>`)
- Null coalescing operator (`??`)
- Constant arrays using `define()`
- Anonymous classes
- Unicode codepoint escape syntax
- `Closure::call()`
- Filtered `unserialize()`
- `IntlChar` new class
- Expectations
- Group `use` declarations
- Generator Return Expressions
- Generator delegation
- Integer division with `intdiv()`
- Session options
- `preg_replace_callback_array()` new function
- CSPRNG Functions
- `list()` can always unpack objects implementing ArrayAccess

##### 7.1
- Nullable types
- Void functions
- Symmetric array destructuring
- Class constant visibility
- `iterable` pseudo-type
- Multi catch exception handling
- Support for keys in `list()`
- Support for negative string offsets
- Support for AEAD in ext/openssl
- Convert callables to Closures with `Closure::fromCallable()`
- Asynchronous signal handling
- HTTP/2 server push support in ext/curl
- Stream Context Options

##### 7.2
- New object type for type declarations
- Extension loading by name
- Abstract method overriding
- Sodium is now a core extension
- Password hashing with Argon2
- Extended string types for PDO
- Additional emulated prepares debugging information for PDO
- Support for extended operations in LDAP
- Address Information additions to the Sockets extension
- Parameter type widening
- Allow a trailing comma for grouped namespaces
- `proc_nice()` support on Windows
- `pack()` and `unpack()` endian support
- Enhancements to the EXIF extension
- New features in PCRE
- SQLite3 allows writing BLOBs
- Oracle OCI8 Transparent Application Failover Callbacks
- Enhancements to the ZIP extension

##### 7.3
- More Flexible Heredoc and Nowdoc Syntax
- Array Destructuring supports Reference Assignments
- Instanceof Operator accepts Literals
- CompileError Exception instead of some Compilation Errors
- Trailing Commas are allowed in Calls
- Argon2id Support

##### 7.4
- Typed properties
- Arrow functions
- Limited return type covariance and argument type contravariance
- Null coalescing assignment operator (`??=`)
- Unpacking inside arrays
- Numeric literal separator
- Weak references
- Allow exceptions from `__toString()`

##### 8.0
- Just-in-time (JIT) compilation
- Named Arguments
- Attributes
- Constructor Property Promotion
- Union Types
- Match Expression
- Nullsafe Operator (`?->`)
- new `static` return type
- new `mixed` type

##### 8.1
- Enumerations (`enum`)
- Readonly Properties
- First-class Callable Syntax
- `new` in initializers
- Pure Intersection Types
- `: never` return type
- `final` class constants
- Explicit Octal numeral notation
- Fibers
- Array unpacking support for string-keyed arrays
- New `#[ReturnTypeWillChange]` attribute.
- New `fsync` and `fdatasync` functions.
- New `array_is_list` function.
- New Sodium XChaCha20 functions.

##### 8.2
- `readonly class`
- Disjunctive Normal Form (DNF) Types
- Allow `null`, `false`, and `true` as stand-alone types
- New "Random" extension
- Constants in traits
- Deprecate dynamic properties
