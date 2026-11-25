
## 12 RSpec ..... 186

- 12.1 Getting Started with RSpec ..... 187
- 12.2 RSpec in Ten Minutes ..... 189
- 12.3 RSpec and Rails ..... 199
- 12.4 Running RSpec ..... 209
- 12.5 RSpec in Practice ..... 209
- 12.6 Creating Your Own Matchers ..... 211
- 12.7 Summarizing RSpec ..... 213

## V Testing Everything All Together ..... 214

## 13 Testing Workflow with Integration Tests ..... 215

- 13.1 What to Test in an Integration Test ..... 216
- 13.2 What's Available in an Integration Test? ..... 216
- 13.3 Simulating Multipart Interaction ..... 218
- 13.4 Simulating a Multiuser Interaction ..... 220
- 13.5 When to Use Integration Tests ..... 223

## 14 Write Better Integration Tests with Webrat and Capybara ..... 224

- 14.1 Installing Webrat and Capybara ..... 225
- 14.2 Using the Acceptance Testing Rodents ..... 226
- 14.3 A Brief Example ..... 229
- 14.4 Webrat and Ajax ..... 232
- 14.5 Capybara and Ajax ..... 232
- 14.6 Why Use the Rodents? ..... 234

## 15 Acceptance Testing with Cucumber ..... 235

- 15.1 Getting Started with Cucumber ..... 235
- 15.2 Writing Cucumber Features ..... 237
- 15.3 Writing Cucumber Step Definitions ..... 240
- 15.4 Making Step Definitions Pass ..... 244
- 15.5 The Edit Scenario: Specifying Paths ..... 246
- 15.6 Login and Session Issues with Cucumber ..... 251
- 15.7 Annotating Cucumber Features with Tags ..... 252
- 15.8 Implicit vs. Explicit Cucumber Tests ..... 253
- 15.9 Is Cucumber Good for You? ..... 255

## VI Testing Your Tests 257

## 16 Using Rcov to Measure Test Coverage 258

### 16.1 85 Percent of What? 259

### 16.2 Installing Rcov 260

### 16.3 Rcov and Rails 261

### 16.4 Rcov Output 262

### 16.5 Command-Line Rcov 264

### 16.6 Rcov and RSpec and Cucumber 267

### 16.7 Rcov Tricks 267

### 16.8 How Much Coverage Is Enough? 269

## 17 Beyond Coverage: What Makes Good Tests? 270

### 17.1 The Five Habits of Highly Successful Tests 271

### 17.2 Troubleshooting 278

### 17.3 From Greenfield to Legacy 281

## 18 Testing a Legacy Application 282

### 18.1 Accept That You're Powerless in the Face of a Higher Power 283

### 18.2 Basic Setup 283

### 18.3 Test-Driven Exploration 285

### 18.4 Dependency Removal 288

### 18.5 Don't Look Back 297

## 19 Performance Testing and Performance Improvement 298

### 19.1 Performance and Benchmark Testing 299

### 19.2 Focusing Test Execution 306

### 19.3 Using Autotest 309

### 19.4 Making Your Tests Faster 313

### 19.5 Using a Faster Test Runner 316

### 19.6 And in the End... 320

## A Sample Application Setup 321

### A.1 Basic Rails 321

### A.2 Devise 322

### A.3 Huddle's Data Models 323

### A.4 First Tests 324

## B Bibliography 326

## Index 327

## Part I

## Getting Started with Testing in Rails

## Chapter 1

## The Goals of Automated Developer Testing

### 1.1 A Testing Fable

Imagine two programmers working on the same task. Both are equally skilled, charming, and delightful people, motivated to do a high-quality job as quickly as possible. The task is not trivial but not wildly complex either; for the sake of discussion, we'll say it's behavior based on a new user registering for a website and entering pertinent information.

The first developer, who we'll call Ernie,¹ says, "This is pretty easy, and I've done it before. I don't need to write tests." And in five minutes Ernie has a working method ready to verify.

Our second developer is, of course, named Bert. Bert says, "I need to write some tests."² Bert starts writing a test, and in five minutes, he has a solid test of the new feature. Five minutes more, Bert also has a working method ready to verify. Because this is a fable, we are going to assume that Ernie is allergic to automated testing, while Bert is similarly averse to manually running against the app in the browser.

At this point, you no doubt expect me to say that even though it has taken Bert more time to write the method, Bert has written code that is more likely to be correct, robust, and easy to maintain. That's true.

- 1. Because that's his name.
- 2. Actually, if Bert is really into Agile, he probably asks, "Who am I going to pair with?" but that's an issue for another day.

But I'm also going to say that there's a good chance Bert will be done before Ernie.

Observe our programmers a bit further. Ernie has a five-minute lead, but both people need to verify their work. Ernie needs to test in a browser; we said the task requires a user to log in. Let's say it takes Ernie one minute to set up the task and run the action in his development environment. Bert verifies by running the test—that takes about ten seconds. (Remember, Bert has to run only one test, not the entire suite.)

Let's say it takes each developer three tries to get it right. Since running the test is faster than verifying in the browser, Bert gains a little bit each try. After verifying the code three times, Bert is only two and half minutes behind Ernie.³

At this point, with the task complete, both break for lunch (a burrito for Bert, an egg salad sandwich for Ernie, thanks for asking). After lunch, they start on the next task, which is a special case of the first task. Bert has most of his test setup in place, so writing the test only takes him two minutes. Still, it's not looking good for Bert, even after another three rounds trying to get the code right. He's still a solid two minutes behind Ernie.

Bear with me one more step, and we'll get to the punch line. Ernie and Bert are both conscientious programmers, and they want to clean their code up with a little refactoring. Now Ernie is in trouble. Each time he tries the refactoring, he has to spend two minutes verifying both tasks, but Bert's test suite still takes only about ten seconds. After three more tries to get the refactoring right, Bert finishes the whole thing and checks it in three and a half minutes ahead of Ernie.⁴

My story is obviously simplified, but let's talk a moment about what I didn't assume. I didn't assume that the actual time Bert spent on task was smaller, and I didn't assume that the tests would help Bert find errors more easily—although I think that would be true.⁵

3. In a slight nod to reality, let's assume that both of them need to verify one last time in the browser once they think they are done. Since they both need to do this, it's not an advantage for either one.

4. Bert then catches his train home and has a pleasant evening. Ernie just misses his train, gets caught in a sudden rainstorm, and generally has a miserable evening. If only he had run his tests....

5. Of course, I didn't assume that Bert would have to track down a broken test in some other part of the application, either.

The main point here is that it's frequently faster to run multiple verifications of your code as an automated test than to always check manually. And that advantage is only going to increase as the code gets more complex.

There are many beneficial side effects of having accurate tests. You'll have better-designed code in which you'll have more confidence. But the most important benefit is that if you do testing well, you'll notice that your work goes faster. You may not see it at first, but at some point in a well-run test-driven project, you'll notice fewer bugs and that the bugs that do exist are easier to find. You'll notice that it's easier to add new features and easier to modify existing ones. As far as I'm concerned, the only code-quality metric that has any validity is how easy it is over time to find bugs and add new behavior.

Of course, it doesn't always work out that way. The tests might have bugs. Environmental issues may mean things that work in a test environment won't work in a development environment. Code changes will break tests. Adding tests to already existing code is a pain. Like any other programming tool, there are a lot of ways to cause yourself pain with testing.

### 1.2 Who Are You?

The goal of this book is to show you how to apply a test-driven process as you build your Rails application. I'll show you what's available and try to give you some idea of what kind of tools are best used in what circumstances. Still, tools come and tools go, so what I'm really hoping is that you come away from this book committed to the idea of writing better code through the small steps of a TDD or BDD process.

There are some things I'm assuming about you.

I'm assuming that you are already comfortable with Ruby and Rails and that you don't need this book to explain how to get started creating a Rails application in and of itself.

I am not assuming you have any particular familiarity with testing frameworks or testing tools used within Rails. If you do have familiarity, you may find some of the early chapters redundant. However, if you have tried to use test frameworks but got frustrated and didn't think they were effective, I recommend Chapter 3, *Writing Your First Tests*, on page 42 and Chapter 4, *TDD, Rails Style*, on page 61, since they walk through the TDD process for a small piece of Rails functionality.
