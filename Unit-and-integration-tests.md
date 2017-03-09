For testing the specs, we peform unit tests using phpUnit and integration tests using Selenium. Usually, requirements or new features are written on story cards, which are then turned into unit and integration tests. We then write code necessary to implement these features, but not more.

# Unit tests

These test use phpUnit. The goal of unit tests is to use single classes (and sometimes files without classes). When classes depend on other classes (via dependency injection etc.), these should be mocked and replaced with mock implementations.

There are some limits are some classes need a HTTP context enviroment.

# Integration tests

These tests use Selenium, a web browser automation tool. Basically, the test starts a server, opens a web browser, navigates to the page and tests it. Hence integration test, as all classes and files are working together for the final web service.

You also need to install `php-curl` and `php-zip` for these tests to succeed.