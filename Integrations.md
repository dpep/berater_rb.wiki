## Rack / Rails
See [rack-berater](https://github.com/dpep/rack-berater)


## Rails
Convert limit errors into a HTTP [status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429)

```ruby
class ApplicationController < ActionController::Base
  rescue_from Berater::Overloaded do
    head :too_many_requests
  end
end
```

## Sidekiq
[Sidekiq Ent](https://github.com/mperham/sidekiq/wiki/Ent-Rate-Limiting) provides a framework for applying limits to Sidekiq jobs and automatically reschedules workers to be retried when limits are exceeded.  Berater limiters can be used seamlessly within this framework by [registering](https://github.com/mperham/sidekiq/wiki/Ent-Rate-Limiting#custom-errors) its error class.

```ruby
# config/initializers/sidekiq.rb

Sidekiq::Limiter.errors << Berater::Overloaded
```
