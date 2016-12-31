# Installation

Installing OkuribitoRails is easy.

## Specify Gem dependencies

```ruby
gem 'okuribito_rails'
```

## Run the installer

Run the installer.

```shell
rails g okuribito_rails:install
```

The installer will automatically configure following settings.
- Create migration files for OkuribitoRails
- Updating `routes.rb` to mount OkuribitoRails
- Create default configuration for OkuribitoRails

## Run db:migrate

```shell
rake db:migrate
```

## Definition of monitoring method

Create a file that defines the method to be monitored.

```ruby
User:
  - '#feed'
  - '#profile'
Micropost:
  - '.from_users_followed_by'
```

And put it in the path defined in `config/initializers/okuribito_rails.rb`.  
(By Default `config/okuribito.yml`)

# How to use

When you launch the Rails application, OkuribitoRails starts monitoring the method call. (According to the description of yaml)  

When a specified method call occurs, OkuribitoRails registers the information in the DB.  
By accessing WebUI, you can view method call status and method call log.

## Viewing monitored methods

By accessing the following URL, you can view the method call status.
```
(RAILS_ROOT)/okuribito_rails/method_call_situations
```

![Sample](https://raw.githubusercontent.com/muramurasan/okuribito_rails/master/doc/method_call_situations.png)

## Viewing call history of monitored methods

By accessing the following URL, you can view the method call log.
```
(RAILS_ROOT)/okuribito_rails/method_call_logs
```

![Sample](https://raw.githubusercontent.com/muramurasan/okuribito_rails/master/doc/method_call_logs.png)