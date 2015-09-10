## Usage

### General use:

```ruby
begin
  method.call
rescue Exception => exception
  Rusen.notify(exception)
end
```

### Rack-based applications (like Rails):

Pre-build the middleware like this:

```ruby
require 'rusen/middleware/rusen_rack'

Rails.application.middleware.use Rusen::Middleware::RusenRack, {
    :sender_address => 'oops@moove-it.com',
    :exception_recipients => %w(dev_team@moove-it.com)
}
```

In this example, smtp settings will be taken from the Rails configuration, unless you explicitly configure them.