# Silverstripe payment instore module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-payment_instore.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-payment_instore)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-payment_instore/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-payment_instore/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-payment_instore/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-payment_instore?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/payment_instore/version)](https://packagist.org/packages/sunnysideup/payment_instore)
[![License](https://poser.pugx.org/sunnysideup/payment_instore/license)](https://packagist.org/packages/sunnysideup/payment_instore)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/payment_instore/d/monthly)](https://packagist.org/packages/sunnysideup/payment_instore)


## TL;DR

Allows the e-commerce customer to choose the
"pay in store" (or pay on pick up) payment option.

### Developers

Nicolaas Francken [at] sunnysideup.co.nz

### Documentation

Please contact author for more details.

Any bug reports and/or feature requests will be
looked at

We are also very happy to provide personalised support
for this module in exchange for a small donation.

### Project Home

See http://code.google.com/p/silverstripe-ecommerce

### Demo

See http://www.silverstripe-ecommerce.com

### Installation Instructions

1. Find out how to add modules to SS and add module as per usual.

2. Review configs and add entries to app/_config/config.yml
(or similar) as necessary.
In the _config/ folder of this module
you can usually find some examples of config options (if any).


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/payment_instore
```

### Configuration



In the `_config` folder you will find the `payment_instore.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `payment_instore.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
