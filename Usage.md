### Usage

On a simple Ruby app you can call it using the following code snippet:

```ruby
begin
  method.call
rescue Exception => exception
  Rusen.notify(exception)
end
```

On Rack applications (like Rails) you can simple use the prebuild middleware like this:

```ruby
require 'rusen/middleware/rusen_rack'

Rails.application.middleware.use Rusen::Middleware::RusenRack, {
    :sender_address => 'oops@moove-it.com',
    :exception_recipients => %w(dev_team@moove-it.com)
}
```

In the example the smtp settings will be obtained from the Rails configuration, unless you explicit configure them. 
