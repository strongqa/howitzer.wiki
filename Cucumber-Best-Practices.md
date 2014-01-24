h1. Draft version cucumber best practice

h2. Features

Feature Files Should Actually be Features, Not Entire Portions of an App

Keep your feature files organized by grouping them by business object, then action and context if any. You can put all the feature files in the same directory. For instance:

<pre>
bank_account_add.feature
bank_account_delete.feature
user_signup.feature
user_signup_when_invited.feature
user_login.feature
</pre>
	
The steps specific to the application should be organized by business object as well (bank_account_steps.rb, user_steps.rb…).
	Keep the file organized grouping the steps by Given / When / Then.

Other option is creating sub folder for each busines object.

+RULES+: 
*  Group feature files by application domain, not actor
* 1 Feature = 1 File

h2. Scenarios

Adding the details to a lower layer of implementation makes it is easier to write declarative scenarios, i.e.

<pre><code class="cucumber">
Given the user navigates to the home page
And enters "username" in the "username" field
And enters "password" in the "password" field
When the user clicks on the login button
Then the user is logged in
</code></pre>

could be written as

<pre><code class="cucumber">
Given the user is logged in
And is on the home page
</code></pre>

Using declarative style helps both the person writing and maintaining the tests in the long run as well as the product owner to see the forest from the trees, i.e. the acceptance criteria of the feature instead of a huge number of specific actions the user needs to take to accomplish the task.

There shouldn’t be any sort of coupling between scenarios. The main source of such coupling is state that persists between scenarios. This can be accidental, or worse, by design. For example one scenario could step through adding a record to a database, and subsequent scenarios depend on the existence of that record.

This may work, but will create a problem if the order in which scenarios run changes, or they are run in parallel. Scenarios need to be completely independent.

Each time a scenario runs, it should run the same, giving identical results. The purpose of a scenario is to describe how your system works. If you don’t have confidence that this is always the case, then it isn’t doing its job. If you have non-deterministic scenarios, find out why and fix them.


If you use the same steps at the beginning of all scenarios of a feature, put them into the feature’s Background. Background steps are run before each scenario. But take care that you don’t put too many steps in there as your scenarios may become hard to understand.

+RULES+:
* Use declarative style
* Make Scenarios Independent and Deterministic
* Use backgrounds wisely

h2. Steps

Should be easily understood just by reading the description.

Each step should do one thing. You should not generally have step patterns containing “and.” For example:

<pre><code class="cucumber">
Given A and B
</code></pre>

should be split into two steps:

<pre><code class="cucumber">
Given A
And B
</code></pre>

Don’t assume that matched phrases must (or should) be enclosed in double quotes. Often quotes are a good idea. They make it visually clear which phrases will be passed to the step definition. For example:

  Given I have "potatoes" in my cart

That’s reasonable. The quotes highlight the parts that change without hurting readability. But sometimes, quotes are just poor style:

  Given I have "7" items in my cart

It should be pretty obvious that the number is variable. The quotes add nothing except noise. A better step would read:

<pre><code class="ruby">
Then /^I have (\d+) items? in my cart$/ do |item_count|
  item_count.to_i.times { ... }
end	
</code></pre>

+RULES+:
* Step description should never contain regexen, CSS or XPath selectors, any kind of code or data structure
* Avoid Using Conjunctive Steps
* anything that is literally specified should be in double quotes, otherwise it should be specified within the sentence.
 

h2. Step definitions

Add a ? immediately following the pluralized word:

<pre><code class="ruby">
Then /^the users? should receive an email$/ do
# ...
end
</code></pre>

You can create non-capturing groups by adding a ?: to the beginning of a otherwise normal group (e.g. (?:some text) rather than (some text)). This is treated exactly like a normal group except that the result will is not captured and thus not passed as an argument to your step definition. This often useful in conjunction with alternation:

<pre><code class="ruby">
And /^once the files? (?:have|has) finished processing$/ do
# ...
end
</code></pre>

Or another pattern I use regularly:

<pre><code class="ruby">
When /^(?:I|they) create a profile$/ do
# ...
end
</code></pre>

if you’re removing a small amount of duplication but adding a lot of complexity, that’s a poor tradeoff

+RULES+:
* Use flexible pluralization.
* Use non-capturing groups to help steps read naturally.
* Simplify step definitions