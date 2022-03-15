## Berater::Limiter
The basic interface for all limiters.

`.limit` - acquire a lock.  Raises a `Berater::Overloaded` error if limits have been exceeded.  When passed a block, it will execute the block unless the limit has been exceeded.  Otherwise it returns the lock, which should be released once completed.
* `capacity` - override the limiter's capacity for this call
* `cost` - the relative cost of this piece of work, default is 1

`.utilization` - a Float representing how much capacity is being used, as a fraction of the limit.  Values >= 1 indicate that the limiter is overloaded and calls to `.limit` will fail.


```ruby
limiter.limit(**opts) do
  # limited work
end

lock = limiter.limit
# do work inline, then manually release lock
lock.release

limiter.limit(cost: 2) do
# do extra expensive work
end

limiter.limit(capacity: 3) do
# do work within a different capacity limit
end
```



## Berater::ConcurrencyLimiter
Limit the amount of work done concurrently, ie. simultaneously.

```ruby
Berater::ConcurrencyLimiter.new(key, capacity, **opts)
```
* `key` - name of limiter
* `capacity` - maximum number of simultaneous requests
* `opts`
  * `timeout` - maximum seconds a lock may be held (optional, but recommended)
  * `redis` - a redis instance

eg. no more than 3 connections at once
```ruby
limiter = Berater::ConcurrencyLimiter.new(:key, 3, timeout: 30)
limiter.limit do
  # allow only three simultaneous requests at a time, for no more than 30 seconds each
end

# or, more conveniently
Berater(:key, 3, timeout: 30) do
  ...
end
```



## Berater::RateLimiter
Useful when you want to limit usage within a given time window.  It uses the [leaky bucket](https://en.wikipedia.org/wiki/Leaky_bucket) algorithm and supports millisecond level granularity.

```ruby
Berater::RateLimiter.new(key, capacity, interval, **opts)
```
* `key` - name of limiter
* `capacity` - maximum number of requests permitted
* `interval` - how often the capacity limit resets.  Either number of seconds or a symbol: `:second`, `:minute`, `:hour`
* `opts`
  * `redis` - a redis instance

eg. 2 times per second
```ruby
limiter = Berater::RateLimiter.new(:key, 2, :second)
limiter.limit do
  # do work, up to twice per second
end

# or, more conveniently
Berater(:key, 2, interval: :second) do
  ...
end
```



## Unlimiter
A limiter which always succeeds.

```ruby
limiter = Berater::Unlimiter.new

1_000_000.times do
  limiter.limit { puts 'yay' }
end
```



## Inhibitor
A limiter which always fails.

```ruby
limiter = Berater::Inhibitor.new

limiter.limit { never! } # raises Berater::Overloaded
```
