# Issue 225: Consider operator+= for const_buffer and mutable_buffer

https://github.com/chriskohlhoff/asio-tr2/issues/225

The buffer classes already have `operator+`.

Marshall implemented `operator+=` in his own implementation. Jonathan Wakely and Chris Kohlhoff both (independently) wished it was there when testing out Jon's implementation.

One LWG member didn't like that +/+= were saturating.

`string_view` uses the name `remove_prefix` for a similar operation.

# Issue 224: Consider SFINAE-enabling associators

https://github.com/chriskohlhoff/asio-tr2/issues/224

Of the three main customisation points `async_result`, `associated_executor` and `associated_allocator`, only `async_result` has a `class = void` template parameter. Some LWG members strongly disliked this, and in the interest of consistency it may be best if either `async_result` loses it or the other two gain it.

# Issue 201: [io_context.exec.comparisons] requires calls to non-const functions

https://github.com/chriskohlhoff/asio-tr2/issues/201

Executor objects are shallow and copyable, so it may make sense for the `context()` member to be const-qualified. It's a similar relationship to that between `polymorphic_allocator` and `memory_resource`.