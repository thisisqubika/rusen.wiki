## Steps to send exception notifications to Log4j

1\. Add Log4j's gem to your Gemfile:

```ruby
  gem 'log4r'
```

2\. Configure Rusen to send notifications to Log4r:

* logger_name _(required)_: Logger used for logging errors.
* log4r_config_file _(optional)_: YAML file containing Log4r configuration.

Sample:

```ruby
Rusen.settings.logger_name = 'MyLogger'
Rusen.settings.log4r_config_file = 'config/log4r.yaml'
```

3\. Optionally, you can configure what do you want to be tracked on Log4r:
 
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