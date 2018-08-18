# Torque PostgreSQL

* [Home](https://github.com/crashtech/torque-postgresql)
* [Bugs](https://github.com/crashtech/torque-postgresql/issues)
* [TODO](https://github.com/crashtech/torque-postgresql/blob/master/TODO.md)

# Description
`torque-postgresql` is a plugin that enhances Ruby on Rails enabling easy access to existing PostgreSQL advanced resources, such as data types and queries statements. Its features are designed to be as similar as Rails architecture and they work as smooth as possible.

100% plug-and-play, with optional configurations, so that can be adapted to your project's design pattern.

# Installation

To install torque-postgresql you need to add the following to your Gemfile:
```ruby
gem 'torque-postgresql', '~> 0.2'
```

Also, run:

```
$ bundle
```

Or for non-Gemfile related usage, simply:

```
$ gem intall orque-postgresql
```

# Usage

These are the currently available features:

* [Configuring](https://github.com/crashtech/torque-postgresql/wiki/Configuring)

## Datatypes

* [Enum](https://github.com/crashtech/torque-postgresql/wiki/Enum)
* [Interval](https://github.com/crashtech/torque-postgresql/wiki/Interval)

## Querying

* [Dynamic Attributes](https://github.com/crashtech/torque-postgresql/wiki/Dynamic-Attributes)
* [Distinct On](https://github.com/crashtech/torque-postgresql/wiki/Distinct-On)
* [Auxiliary Statements](https://github.com/crashtech/torque-postgresql/wiki/Auxiliary-Statements)
* [Inherited Tables](https://github.com/crashtech/torque-postgresql/wiki/Inherited-Tables)

# How to Contribute

To start, simply fork the project, create a `.env` file following this example:

```
DATABASE_URL="postgres://USER:PASSWORD@localhost/DATABASE"
```

Run local tests using:
```
$ bundle install
$ bundle exec rake spec
```
Finally, fix and send a pull request.