### Syntax

SmartTodo uses a syntax derived from the regular `TODO` comment in order to not break existing tools (IDE, code coverage ...)

```ruby
# TODO(on: date('2019-18-01'), to: 'foo@example.com')
#   This is a comment that will be see
```

A SmartTodo starts with the keyword `TODO` followed by `()`, just like regular ruby method calls (in fact SmartTodo expects a valid ruby syntax).
