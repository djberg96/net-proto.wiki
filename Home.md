## Overview

The net-proto gem is a small library to get protocol information. It essentially wraps the `getprotoent`, `getprotobyname` and `getprotobynumber` C functions.

## Installation

`gem install net-proto`

## Prerequisites
ffi 1.0.0 or later.

## Synopsis

```ruby
require 'net/proto'

# Using generic method - this should be preferred.
Net::Proto.get_protocol(1)      # => 'icmp'
Net::Proto.get_protocol('icmp') # => 1

# Using type specific methods
Net::Proto.getprotobynumber(6)   # => 'tcp'
Net::Proto.getprotobyname('tcp') # => 6

# Iterating over all protocols
Net::Proto.getprotoent do |ent|
  p ent
end
```

## MS Windows

The version for MS Windows has some additional functionality. For both the `getprotobyname` and `getprotobynumber` methods, you can provide optional handle and message arguments. If present, the method becomes asynchronous, yielding the handle and message to a block. The handle will receive the message upon completion of the request.

```ruby
# For example
Net::Proto.getprotobyname('tcp', SOME_WINDOW, SOME_MSG){ |num, handle| ... }
```

## Alternatives

Some of this information can already be obtained via the `socket` library using baked in constants, e.g. `Socket::IPPROTO_TCP`.