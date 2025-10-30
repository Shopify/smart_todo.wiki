ℹ️ Events are what causes your TODO to expire and be reminded about it.

Here is the list of built-in events SmartTodo provides:

#### 🕐 date

`date` will expire your TODO on a specific date and time. This event expects one `String` argument and needs to be a correctly formatted date (parseable by `Time.parse`).

##### Example
```ruby
# TODO(on: date('2019-08-07'), to: '...')
# TODO(on: date('2019/08/02'), to: '...')
# TODO(on: date('2019-08-02 16:54:00'), to: '...')
# TODO(on: date('2019-08-02 16:54:00 +0000'), to: '...')

# With optional context attribute to link to a GitHub issue
# TODO(on: date('2025-02-01'), to: 'team@example.com', context: "shopify/smart_todo#108")
```

-----------------------------

#### :octocat: pull_request_close

`pull_request_close` will expire your TODO when a **GitHub** Pull Request is closed. This event expects three arguments. In order: The organization name, the repository name, and the PR number.


⚠️ If the repository is **private**, you'll need to expose a GitHub token in the environment with the `repo` scope.
  The token needs to be exposed in the `SMART_TODO_GITHUB_TOKEN` environment variable.

##### Example
```ruby
# TODO(on: pull_request_close('rails', 'rails', 5431), to: '...')
# TODO(on: pull_request_close('rails', 'sprockets', 2233), to: '...')

# With optional context attribute to link to a related issue
# TODO(on: pull_request_close('shopify', 'app', 1234), to: 'team@example.com', context: "shopify/app#5678")
```

----------------------------

#### :octocat: issue_close

`issue_close` will expire your TODO when a **GitHub** issue is closed. This event expects the exact same arguments as the `pull_request_close` above.

⚠️ Please see the warning from the `pull_request_close` event above.

##### Example
```ruby
# TODO(on: issue_close('rails', 'rails', 33521), to: '...')
# TODO(on: issue_close('rails', 'sprockets', 45678), to: '...')

# With optional context attribute to link to a related issue
# TODO(on: issue_close('shopify', 'app', 100), to: 'dev@example.com', context: "shopify/app#999")
```

----------------------------

#### 💎 gem_release

`gem_release` will expire your TODO when a gem is released on RubyGems.org with a specific version. This event expects the name of the gem and the version(s) specifiers. The version specifier syntax are the exact same as what you are used to from the Gemfile.

##### Example
```ruby
# Expire your TODO when Rails 6.0 is released
# TODO(on: gem_release('rails', '6.0'), to: '...')  

# Expire your TODO when Rails gets a new release in the 5.x.x series
# TODO(on: gem_release('rails', '> 5.2', '< 6'), to: '...')

# See the explanation of `~>` https://guides.rubygems.org/patterns/#pessimistic-version-constraint
# TODO(on: gem_release('rails', '~> 6.1'), to: '...')

# With optional context attribute to link to a GitHub issue
# TODO(on: gem_release('rails', '> 7.2'), to: 'dev@example.com', context: "rails/rails#456")
```

-------------------

#### 💎 gem_bump

`gem_bump` will expire your TODO when a gem inside your Gemfile.lock snapshot gets updated to a specific version. This event expects the name of the gem and the version(s) specifiers. The version specifier syntax are the exact same as what you are used to from the Gemfile.

##### Example
```ruby
# Expire your TODO when Rails 6.0 is released
# TODO(on: gem_bump('rails', '6.0'), to: '...')  

# Expire your TODO when Rails gets a new release in the 5.x.x series
# TODO(on: gem_bump('rails', '> 5.2', '< 6'), to: '...')

# See the explanation of `~>` https://guides.rubygems.org/patterns/#pessimistic-version-constraint
# TODO(on: gem_bump('rails', '~> 6.1'), to: '...')

# With optional context attribute to link to a GitHub issue
# TODO(on: gem_bump('activerecord', '> 7.0'), to: 'team@example.com', context: "shopify/app#789")
```

-------------

#### 💎 ruby_version

`ruby_version` will expire your TODO when the current Ruby version fulfill the requirements.

##### Example
```ruby
# Expire your TODO when Ruby 3.3 is used
# TODO(on: ruby_version(">= 3.3.0"), to: '...')

# With optional context attribute to link to a GitHub issue
# TODO(on: ruby_version('>= 3.3'), to: 'team@example.com', context: "ruby/ruby#123")
```


-------------

More built-in events will be added as this gem matures and support for writing your own events will be added soon.

---

**Note:** All events support an optional `context` attribute that can link to a GitHub issue for additional context. Use the format `context: "org/repo#issue_number"`. When the TODO is triggered, the notification will include information about the linked issue.
