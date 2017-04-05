## Standard upgrading process

Typically you can use a universal solution described here https://github.com/strongqa/howitzer#upgrading-howitzer

## Quick manual migration

Sometimes, it is easier to migrate manually. A classical case is a migration between minor versions. Here is how to do that based on a migration example from v2.0.0 to v2.0.1

* Make sure you have stable green test suite on old version of Howitzer
* Open your project for migration
* Specify required Howitzer version in the project Gemfile file.
* Execute `bundle howitzer update` command from a terminal.
* Take a look at [Howitzer changelog](https://github.com/strongqa/howitzer/blob/master/CHANGELOG.md). You can find links there for a code comparison between different versions. In our case, it is https://github.com/strongqa/howitzer/compare/v2.0.0...v2.0.1
If you need to compare other versions, just change ones in URL.
* Navigate to `Files Changed` tab to see a difference.
* Go through all changes quickly and take your attention to changed files in `generators` folder.
* Apply one by one all changes from `generators` folder to your project.
```
>>> config/capybara.rb
**Update:** Capybara::Screenshot.prune_strategy = :keep_all

>>> config/default.yml
**Add:** app_api_protocol: http
**Remove:** cloud_bstack_resolution: '1024x768' (duplication)
**Add:** mail_wait_time: 60
**Remove:** mailgun_idle_timeout: 60

>>> features/support/env.rb (if Cucumber based project)
**Remove**: all hooks

>>> features/support/hooks.rb (if Cucumber based project)
**Add**: content from https://github.com/strongqa/howitzer/blob/v2.0.1/generators/cucumber/templates/hooks.rb

>>> Gemfile
***Update***: gem 'poltergeist', git: 'https://github.com/teampoltergeist/poltergeist.git', branch: :master

>>> spec/spec_helper.rb (if RSpec/Turnip based project)
***Update***: with content from https://github.com/strongqa/howitzer/blob/v2.0.1/generators/rspec/templates/spec_helper.rb
```
* Make sure you still have green test suite on new version of Howitzer
* Refactor existing code with new features
* Make sure you still have green test suite on new version of Howitzer
```
*) new `out` method for Cucumber
*) within_xxx_element for pages and sections
*) wait_for_xxx_element for pages and sections
*) wait_time method for emails 
```

* Enjoy it!















