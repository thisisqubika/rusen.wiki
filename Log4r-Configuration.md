If you want to send the exceptions to Log4r you can use this to help you to configure it.

First you need to add the corresponding gem to your Gemfile.

```ruby
  gem 'log4r'
```

Then you need to configure Rusen to send notifications to Log4r

* logger_name _(required)_: Logger used for logging errors.
* log4r_config_file _(optional)_: YAML file that contains Log4r configuration. Rusen will load that file when given.

Sample:

```ruby
Rusen.settings.logger_name = 'MyLogger'
Rusen.settings.log4r_config_file = 'config/log4r.yaml'
```

And optionally you can configure what do you want to be tracked on Log4r.
 
Sample of Log4r configuration file contents:

```
log4r_config:
  loggers:
    - name: error_notifications
      level: ERROR
      trace: false
      outputters:
        - logfile
        - stdoout

  outputters:
    - type: FileOutputter
      name: logfile
      filename: 'log/service.log'

    - type: StdoutOutputter
      name: stdout
```