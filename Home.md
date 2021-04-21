### Summary
_SmartTodo_ is a gem designed to enhance regular `TODO` comments in your codebase.

There is a multitude of reasons to write TODO comments in your code and I think it's a good practice. The problem is that they tend to become stale and can be easily forgotten by their original authors.
Furthermore, if the original author leaves your organisation, there is a high chance that the TODO they wrote will remain in your codebase for longer than it should.

----------------------------------

### Example
Here is a concrete example of how SmartTodo can help you:

```ruby
module MyMonkeyPatch
  def foo
    puts 'hello'
  end
end

# Without SmartTodo
#
# TODO: Library has a bug in version 2.3, we proposed a fix upstream but are waiting for the maintainer to accept it. We can remove this monkey patch when https://github.com/johncena/library/pulls/32 is merged.
#
# With SmartTodo
#
# TODO(on: pull_request_close('johncena', 'library', 32), to: 'user@example.com')
#   Library has a bug in version 2.3, we proposed a fix
#   upstream but are waiting for the maintainer to accept it.
Library::ImportantClass.prepend(MonkeyPatch)
```

When the Pull Request `#32` is gonna get merged, SmartTodo will send a Slack message to the assigned user, letting them know the TODO is ready to be addressed. If for some reasons, the TODO assignee is no longer part of your organisation, the Slack message will be send to a fallback channel of your choice (configurable with the command line)

<p align="center">
<img width="600" alt="Screenshot 2019-07-19 at 02 14 51" src="https://user-images.githubusercontent.com/8122246/61500328-05aa1a80-a9cb-11e9-8d02-afcd9e2e4a16.png">
</p>

Head to the [Syntax page](https://github.com/Shopify/smart_todo/wiki/Syntax) to know how to write a SmartTodo.