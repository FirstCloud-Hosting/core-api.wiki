## Configuration

This API is configurable with config/config.ini file.

This file is formatted with multiple blocks:
* [DEFAULT] block
* [MYSQL] block
* [SMTP] block
* [MEMCACHED] block
* [REDIS] block

### DEFAULT

This block contains global configurations of API:
* SECRET_KEY : this value is used for security and cryptographic functions. Please use complex and random key.
* DATABASE_MODULE : this value declares which database engine is used. Currently, only MYSQL is available.
* SESSION_LIFETIME : this value declares lifetime of session in seconds before deletion. A session is created after authentication.
* REDIS : this value is True or False and enable or disable Redis engine. We recommend setting this value in production.
* MEMCACHED : this value is True or False and enable or disable Memcached engine. We recommend Redis in production.
* ENVIRONMENT : this value is devel, production or demo and is used for enable devel logs. In production we recommend to set this value at "production".
* DEMO_VALIDITY : this value is only available is "ENVIRONMENT" to "demo". It's used for create temporary organization with validity in days.
* APP_URL : this value is used for set URL in mail sent by API. This URL is the address of dashboard/manager.

### MYSQL

This block contains database configurations of API:
* DATABASE : this value is database name
* USERNAME : this value is database username
* PASSWORD : this value is database password
* HOST :  this value is database host address
* PORT : this value is database remote port

### SMTP

This block contains SMTP configurations of API:
* SERVER: this value is SMTP host addres
* PORT : this value is SMTP remote port
* USERNAME : this value is SMTP username
* PASSWORD :  this value is SMTP password
* ENABLE_TLS : this value is SMTP TLS support

### MEMCACHED

This block contains MEMCACHED configurations of API (if enabled in DEFAULT configurations):
* SERVER: this value is memcached host address
* PORT : this value is memcached remote port

### REDIS

This block contains REDIS configurations of API (if enabled in DEFAULT configurations):
* SERVER: this value is redis host address
* PORT : this value is redis remote port