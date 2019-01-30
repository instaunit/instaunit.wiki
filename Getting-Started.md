**Instaunit** lets you write declarative tests for your Web services in a simple [YAML](https://en.wikipedia.org/wiki/YAML)-based document format. You define the request that it should make, the response it should expect, and Instaunit takes care of the rest.

Instaunit supports a number of advanced features you'll want as your tests grow more sophisticated. In this guide we'll start with a very basic example and incrementally add features and complexity as we would for a real project.

# Concepts

Instaunit is a command-line tool that takes a set of *Test Suites* (and some configuration) as input, executes those tests, and reports the results of those tests as output. While it can do a whole lot more – like mocking service endpoints, generating documentation, and interacting with Websockets – running tests and printing their results is the core of Instaunit.

## Test Case
A *Test Case* represents a single unit of work performed by Instaunit. More specifically it represents:

* An HTTP request that should be made,
* The response that is expected from that request, and
* Details about how the request and response should be interpreted.

## Test Suite
A *Test Suite* represents a set of Test Cases, their dependencies, setup and teardown tasks, and accompanying documentation. A Test Suite is defined in a single YAML file which encompasses this information. A Test Suite containing a single Test Case is, for practical purposes, the smallest unit of work Instaunit can process.

## Mock Services
Instaunit can be used to [mock](https://en.wikipedia.org/wiki/Mock_object) one or many services. These services are accessible by Test Cases that are running at the same time. You can define mock endpoints that will match routes and respond with canned responses to avoid dependencies on external services.

# The Bare Minimum

At its most basic, a test only needs a few lines to be useful. The following example will make a `GET` request to `https://www.google.com/` and expect a `200/Ok` status code on response.

```yml
-
  request:
    method: GET
    url: https://www.google.com/
  response:
    status: 200
```

Running the above produces output that looks something like this (albeit a bit more colorful):


