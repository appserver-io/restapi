# Version 3.0.0

## Bugfixes

* None

## Features

* Compatibility with PHP 8 (requires at least 8.2)
* Update to jms/serializer 3, which writes dates as RFC 3339 (+02:00 instead of +0200) and keeps the trailing zero of floats (1.0 instead of 1)
* ObjectConstructor matches the signature of the ObjectConstructorInterface of jms/serializer 3
* Update to zircote/swagger-php 2.1, the annotations are the same
* Handle \Throwable instead of \Exception only, ResponseFactoryInterface::createResponse() expects a \Throwable

# Version 2.0.0

## Bugfixes

* None

## Features

* Add container based object constructor

# Version 1.2.0

## Bugfixes

* None

## Features

* Add basic support for parameters with collection format `multi`

# Version 1.1.2

## Bugfixes

* None

## Features

* Ignore Doctrine annotation exceptions and continue parsing for Zircote Swagger annoations

# Version 1.1.1

## Bugfixes

* Fixed invalid class name in HeaderWrappr class

## Features

* None

# Version 1.1.0

## Bugfixes

* None

## Features

* Refactoring for OAS 2

# Version 1.0.2

## Bugfixes

* Set IdenticalPropertyNamingStrategy for JMS Serializer

## Features

* None

# Version 1.0.1

## Bugfixes

* Remove Travis-CI configuration for PHP 5.5

## Features

* None

# Version 1.0.0

## Bugfixes

* None

## Features

* Initial Release
