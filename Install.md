```gem install berater```

Configure a default redis connection.

```ruby
Berater.configure do |c|
  c.redis = Redis.new
end
```