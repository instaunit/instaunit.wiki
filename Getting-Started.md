**Instaunit** lets you write declarative integration tests for your Web services in a simple [YAML](https://en.wikipedia.org/wiki/YAML)-based document format. You define the request that it should make, the response it should expect, and Instaunit runs them. Using Instaunit to manage the repetitive details of executing requests and evaluating responses allows you to write tests faster and focus on the business logic of your services.

Instaunit supports a variety of advanced features you'll want as your tests grow more sophisticated. In this guide we'll start with a very basic example and incrementally add features and complexity, as we would for a real project.

# Concepts

Instaunit is a command-line tool that takes a set of *test suites* (and some configuration) as input, executes the *test cases* defined in those suites, and reports their results as output. While it can do a whole lot more – like mocking service endpoints, generating documentation, and interacting with Websockets – running tests and printing their results is the core of Instaunit.

### Test Case
A test case represents a single unit of work performed by Instaunit. More specifically it represents:

* An HTTP request that should be made,
* The response that is expected from that request, and
* Details about how the request and response should be interpreted.

### Test Suite
A test suite represents a set of test cases, their dependencies, setup and teardown tasks, and accompanying documentation. A test suite is defined in a single YAML file which encompasses this information.

A test suite containing a single test case is, for practical purposes, the minimal input Instaunit can process.

### Mock Services
Instaunit can be used to [mock](https://en.wikipedia.org/wiki/Mock_object) services. These services are run in parallel with – and are accessible by – test cases. You can define mock endpoints that will match specific route patterns and respond with canned responses to avoid dependencies on external services without having to write special testing code.

In fact, you can use mock services without even running any test cases. If Instaunit is invoked with only mock services and no tests it will run those services indefinitely so you can make requests against it manually.

### Managed Processes
Instaunit can manage one or more processes for the duration of your tests. Managed processes are executed by Instaunit when starting up, inherit Instaunit's environment (unless explicitly overridden), and are interrupted when tests complete.

This can be used to start the service that is being tested before tests are run against it in a CI/CD environment. Managed processes can be defined globally via the `-exec` flag, or in specific test suites.

# A Super Basic Test Suite

At its most basic, a test suite only needs a few lines to be useful. The following example will make a `GET` request to `https://www.google.com/`, expect a `200/Ok` status code on response, and report the results.

```yml
-
  request:
    method: GET
    url: https://www.google.com/
  response:
    status: 200
```

Running the above produces output that looks something like this (albeit a bit more colorful):

```
$ instaunit tutorial.yml
====> tutorial.yml
----> GET https://www.google.com/

Finished in 347.824911ms.

 PASS!  The test passed.
```

## Using Relative URLs

In practice, you probably don't want to use absolute URLs for your test endpoints as this would couple your tests too closely with a specific host. Test cases can use relative URLs instead of absolute ones, in which case they are resolved against the *base URL*, which can be set via the `-base-url` command line flag.

We can modify our test so that it can be run against different hosts without changing its semantics:

```yml
-
  request:
    method: GET
    url: /
  response:
    status: 200
```

```
$ instaunit -base-url https://www.google.com tutorial.yml
====> tutorial.yml
----> GET /

Finished in 347.824911ms.

 PASS!  The test passed.
```
