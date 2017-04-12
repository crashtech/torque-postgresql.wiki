# Torque PostgreSQL

* [Home](https://github.com/crashtech/torque-postgresql)
* [Bugs](https://github.com/crashtech/torque-postgresql/issues)
* [TODO](https://github.com/crashtech/torque-postgresql/blob/master/TODO.md)

# Description
`torque-postgresql` is a plugin that works on top of Rails' pre-existing database features to enable easy access to existing postgresql resources, such as data structures and queries statements.

# Installation

To install torque-postgresql you need to add the following to your Gemfile:
```ruby
gem 'torque-postgresql', '~> 0.1'
```

Also, run:

```
$ bundle
```

# Usage
These are the currently available resources:
* [Configuring](https://github.com/crashtech/torque-postgresql/wiki/Configuring)
## Data types
* [Enum](https://github.com/crashtech/torque-postgresql/wiki/Enum)
* [Interval](https://github.com/crashtech/torque-postgresql/wiki/Interval)
## Querying
* [Distinct On](https://github.com/crashtech/torque-postgresql/wiki/Distinct-On)
* [Auxiliary Statements](https://github.com/crashtech/torque-postgresql/wiki/Auxiliary-Statements)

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

## License

Copyright (c) 2017- Carlos Silva. See [The MIT License](MIT-LICENSE) for further details.