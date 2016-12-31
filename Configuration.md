OkuribitoRails supports the following setting in `config/initializers/okuribito.rb`.

## Example (Default)
```ruby
OkuribitoRails.configure do |config|
  config.setting_path = "config/okuribito.yml"
  config.once_detect = true
  config.prohibit_webui = ["test"]
  config.prohibit_observe = ["test"]
  config.force_eager_load = ["test"]
end
```

## Available configuration options
- setting_path (required)
  - OkuribitoRails monitor methods that specified in the YAML file.
- once_detect
  - OkuribitoRails detect method calls only once during application running.
- prohibit_webui
  - OkuribitoRails hide web UI in the specified environment.
- prohibit_observe
  - OkuribitoRails does not monitor method calls in the specified environment.
- force_eager_load
  - OkuribitoRails run `Rails.application.eager_load!` in the specified environment.
  - This option is required when monitor method calls for test/development environment.