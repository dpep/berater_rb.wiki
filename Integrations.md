## Rails
Convert limit errors into a HTTP [status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429).  Use [rack-berater](https://github.com/dpep/rack-berater) or handle it directly:


```ruby
class ApplicationController < ActionController::Base
  around_action :limit
  rescue_from Berater::Overloaded { head :too_many_requests }

  private

  def limit
    # limit users to 10 API calls per second
    Berater("ingress_limiter:#{user_id}", 10, :second) { yield }
  end
end
```

## Sidekiq
[Sidekiq Ent](https://github.com/mperham/sidekiq/wiki/Ent-Rate-Limiting) provides a framework for applying limits to Sidekiq jobs and automatically reschedules workers when limits are exceeded.  Berater limiters can be used seamlessly within this framework by [registering](https://github.com/mperham/sidekiq/wiki/Ent-Rate-Limiting#custom-errors) its error class.

```ruby
# config/initializers/sidekiq.rb

Sidekiq::Limiter.errors << Berater::Overloaded
```
