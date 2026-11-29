# Text Redefinition

Some of the newer interpreted languages give you a very nice way to break dependencies. When they are interpreted, methods can be redefined on the fly. Here is an example in the language Ruby:

```
# Account.rb
class Account
  def report_deposit(value)
    ...
  end

  def deposit(value)
    @balance += value
    report_deposit(value)
  end

  def withdraw(value)
    @balance -= value
  end
end
```

If we don't want report_deposit to run under test, we can redefine it in the test file and place tests after the redefinition:

```
# AccountTest.rb
require "rubygems"
require "Account"

class Account
  def report_deposit(value)
  end
end

# tests start here
class AccountTest < RUNIT::TestCase
  ...
end
```

It's important to note to note that we aren't redefining the entire Account class here—just the report_deposit method. The Ruby interpreter interprets all lines in a Ruby file as executable statements. The class Account statement opens a definition of the Account class so that additional definitions can be added to it. The def report_deposit(value) statement starts the process of adding a definition to the open class. The Ruby interpreter doesn't care whether there already is a definition of that method, if there is one; it just replaces it.