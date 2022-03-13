```gem install berater```

or use a Gemfile
```ruby
gem 'berater', '>= 0.13'
```

## Configure
Set a default redis connection.

```ruby
Berater.configure do |c|
  c.redis = Redis.new
end
```

or add [middleware](https://github.com/dpep/berater_rb/wiki/Middleware)
```ruby
Berater.configure do |c|
  c.middleware.use Berater::Middleware::FailOpen
end
```