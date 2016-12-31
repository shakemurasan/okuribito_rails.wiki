OkuribitoRails supports the following setting in `config/initializers/okuribito.rb`.

## Example
```ruby
OkuribitoRails.configure do |config|
  config.setting_path = "config/okuribito.yml"
  config.once_detect = true
  config.prohibit_webui = ["test"]
  config.prohibit_observe = ["test"]
  config.force_eager_load = ["test"]
end
```

## Available settings
- setting_path
  - The path of the yaml file that describes the method you want to monitor.
- once_detect
  - Detecting method calls only once during application running.
- prohibit_webui
  - You will not be able to access the Web UI in the specified environment.
- prohibit_observe
  - OkuribitoRails will not monitor method calls in the specified environment.
- force_eager_load
  - OkuribitoRails run `Rails.application.eager_load!` in the specified environment.
