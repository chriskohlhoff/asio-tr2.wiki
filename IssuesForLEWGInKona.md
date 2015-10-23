# Issue #225: Consider operator+= for const_buffer and mutable_buffer

https://github.com/chriskohlhoff/asio-tr2/issues/225

Marshall implemented this in his own implementation. Jonathan Wakely and Chris Kohlhoff both (independently) wished it was there when testing out Jon's implementation.

One LWG member didn't like that +/+= were saturating. `string_view` uses the name remove_prefix for the same concept.

