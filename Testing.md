Berater has a few tools to make testing easier, and it plays nicely with [Timecop](https://github.com/travisjeffery/timecop).


## test_mode
Force all `.limit` calls to either pass or fail, without hitting Redis.  Berater itself is extensively tested to ensure functionality - you're welcome to retest the library, but by and large your test suite should bypass the internals and explicitly test pass/fail behavior using `Berater.test_mode`.  This will improve test performance and stability.


```ruby
require 'berater/test_mode'

describe 'MyTest' do
  let(:limiter) { Berater.new(:key, 1, :second) }
  
  context 'with test_mode = :pass' do
    before { Berater.test_mode = :pass }

    it 'always works' do
      10.times { limiter.limit { ... } }
    end
  end

  context 'with test_mode = :fail' do
    before { Berater.test_mode = :fail }

    it 'always raises an exception' do
      expect { limiter.limit }.to raise_error(Berater::Overloaded)
    end
  end
end
```


## rspec
rspec matchers and automatic flushing of Redis between examples.

```ruby
require 'berater/rspec'

describe 'MyTest' do
  let(:limiter) { Berater.new(:key, 1, :second) }

  it 'rate limits' do
    limiter.limit
    
    expect { limiter.limit }.to be_overloaded
  end
end
```

Or through `spec/spec_helper.rb`:
```ruby
require 'berater/rspec'

RSpec.configure do |config|
  config.before { Berater.test_mode = :pass }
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
