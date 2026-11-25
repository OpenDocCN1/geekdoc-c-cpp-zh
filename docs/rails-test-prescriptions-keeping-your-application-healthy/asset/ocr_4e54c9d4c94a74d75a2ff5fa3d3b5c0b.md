The key to using Testbed is to pass literals or simple objects to the testbed and let the block do the heavy lifting. In this example from a timesheet application. Testbed uses Timecop (described in Section 6.11, Timecop, on page 97) to freeze a date and then creates a factory object and calculates a resource's anniversary in a given year:

```
testbed "calculate anniversary" do |start_date, year|
  Timecop.freeze(2009, 6, 1)
  resource = Resource.make(:start_date => start_date.to_date)
  resource.start_date_anniversary(year).to_s(:db)
end
verify_that("May 6, 2007", 2008).returns("2008-05-06")
verify_that("May 6, 2007", nil).returns("2009-05-06")
```

# 11.8 When to Use Shoulda

Originally. Shoulda was let into the world as a way to get many of the advanced features of RSpec without the heavy commitment that RSpec entailed and without some of the more magical features of RSpec syntax that some people don't like. Over time, the Shoulda team became more comfortable with RSpec, and now Shoulda is probably best understood as a way to make single-assertion testing easier, no matter which other tools are in your toolbox.

I love the clarity of the single-line style, especially in simple cases, and that's the way I work by default. That said, it's possible for those tests to get so tangled in nested contexts that they become hard to read. If you start to have test failures because other people on your team can't trace the flow of action in tests, that's a real problem and an indication that you need to dial the nested contexts back. Also, keep an eye on test speed, and watch out for slow running setups that have to be run for multiple single-assertion tests.

Now that we've seen how contexts and single-line testing work within Test::Unit, it's time to see how they play out in RSpec, a library written from scratch to support a very strongly natural-language way of specifying application behavior.