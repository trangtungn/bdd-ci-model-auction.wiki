# TDD?

   - [Test Driven Development](https://semaphoreci.com/blog/test-driven-development)
   - Test-First Programming
   - allows **short feedback loops** where developers write just the right amount of code and design to make the software work


     ![TDD](https://github.com/trangtungn/bdd-ci-model-auction/blob/main/public/images/tdd.jpeg)

   - [Mocking technique](https://semaphoreci.com/community/tutorials/mocking-with-rspec-doubles-and-expectations)

# BDD?

   - [Behavior-Driven Development](https://semaphoreci.com/community/tutorials/behavior-driven-development)
   - is a software development process which is about minimizing feedback loop
   - combines general techniques and principles of **Test Driven Development** (TDD)
   - what, not how: We think about what the system does, rather than how it does it.
   - is not UI testing.

     ![BDD](https://github.com/trangtungn/bdd-ci-model-auction/blob/main/public/images/bdd.jpeg)

# Testing Frameworks:

   A. [**Capybara**](https://semaphoreci.com/community/tutorials/integration-testing-ruby-on-rails-with-minitest-and-capybara#what-is-integration-testing): for writing integration tests.
      - an acceptance test framework for webapp.
      - to do end-to-end testing in Rails applications.
      - to simulate a user on a web page and interact with the web page.
      - runs in headless mode by default.

   B. [**Cucumber**](https://medium.com/@enikozsoldos93/cucumber-in-ruby-on-rails-1a4c2561ae54):
      - testing framework
      - allows tester to use Behavior-Driven Development (BDD)
      - to write tests in a natural language syntax.