## Overview

The net-proto gem is a small library to get protocol information. It essentially wraps the `getprotoent`, `getprotobyname` and `getprotobynumber` C functions.

## Installation

`gem install net-proto`

## Prerequisites
ffi 1.0.0 or later.

## Synopsis

```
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