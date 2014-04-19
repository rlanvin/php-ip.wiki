# IPv4 IPv6 manipulation library for PHP

Please feel free to read the source code to find more documentation.

## IP Addresses

### Creation

IP addresses can be created either directly by instantiating `IPv4` or `IPv6`, or using the factory method `IP::create($ip)`.

```php
$ip = new IPv4('192.168.0.1');
$ip = new IPv6('2001::db8::');

$ip = IP::create('192.168.0.1'); // return IPv4
$ip = IP::create('12001::db8::'); // return IPv4
```

It's also possible to create an IP address object from various types:

* An signed integer (such as the result of `ip2long`), a double containing an signed/unsigned integer value, or an string containing an unsigned integer value. In the factory method, integers less than 2^32 will be considered to be IPv4 by default.
* A binary string (such as the result of `inet_pton`). Binary strings must be exactly 4 chars (32 bits) for IPv4 and 16 chars (128 bits) for IPv6.
* A GMP ressource number (IPv6 only).

A `InvalidArgumentException` will be thrown in the value provided cannot be converted as an IP address.

### Conversions to string and integer

### Operators

### Methods

## Networks

### Creation

### Operations