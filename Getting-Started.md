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

# A Minimal Test Suite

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

## Making Improvements

### Using a Base URL

In practice, you probably don't want to use absolute URLs for your test endpoints as this would couple your tests too closely with a specific host. Test cases can use relative URLs instead of absolute ones, in which case relative paths are resolved against the *base URL*, which can be set via the `-base-url` command line flag.

For example, a test that specifics the path `/users`, when run with the `-base-url` `http://localhost:9000/v1` will actually be run against the endpoint `http://localhost:9000/v1/users`.

Absolute URLs in test cases (those which include a `scheme://`) will remain unchanged when using a base URL.

### Headers

Headers can be defined for both requests and responses in test cases. When defined for a request, the headers will be set on the request Instaunit makes. When defined for a response, the headers are expected to be set on the response; if they are not or they do not match the expected value, the test will fail.

```yaml
headers:
  Content-Type: application/json
  Accept: application/json
```

The `Content-Type` header, in particular, has special meaning when evaluating test cases semantically as it allows Instaunit to understand how it should interpret the response entities.

### Using Authentication

Many services require authentication and that is something we probably want to test. While we could define an `Authorization` header manually, Instaunit provides support for an [HTTP Basic Auth](https://en.wikipedia.org/wiki/Basic_access_authentication) property so you can just declare the username and password and Instaunit will build the necessary headers for you.

```yml
basic-auth:
  username: APIKEY
  password: SECRET
```

The generated `Authorization` header will be merged with any other headers that have been defined for the request.

### Entities

In our minimal example there is a notable omission: we only check the response status code, we don't actually evaluate the content of the response. Both requests and responses may contain an `entity` property, which defines the entity that is sent with the request and, on response, the entity that is expected as a result.

```yaml
entity: |
  {"status": "ok"}
```

### A More Complete Example

```yml
-
  request:
    method: GET
    url: /
    basic-auth:
      username: APIKEY
      password: SECRET
    headers:
      Content-Type: application/json
      Accept: application/json
  
  response:
    status: 200
    headers:
      Content-Type: application/json
    entity: |
      {
        "status": "ok"
      }
```

# Semantic Comparison

By default, Instaunit will compare expected and actual response entities byte-for-byte to determine if they are equal. In some cases this is desired, however, in many cases it can introduces arbitrary, immaterial differences between what would otherwise be identical values.

For example, two JSON entities might use slightly different formatting for whitespace which would cause them to be considered different when compared. For example:

```json
{"status":"ok"}
```

Is not byte-for-byte identical to the following, even though they are semantically identical.

```json
{
  "status": "ok"
}
```

Instaunit can interpret certain entity formats semantically to ignore these differences and compare the parsed result of the entities instead. This also allows Instaunit to produce more meaningful errors at the field level rather than treating the entire entity as a single unit.

Currently, only JSON entities support semantic comparison.

### Using Semantic Comparison

To compare entities semantically, we must instruct Instaunit to parse the entities and compare the results instead of the literal entity bodies. We do this by setting the `compare` property to `semantic`.

```yaml
compare: semantic
```

Instaunit must know what format it should interpret the entities as, so in order to use semantic comparisons the response must set the `Content-Type` header to a supported value and the test case must expect this header. Currently, `application/json` is the only supported content type. Instaunit parses both the expected and actual responses as the same format.

In unusual cases, the response may omit a `Content-Type` or use a value that Instaunit does not understand. While this is probably best considered a bug in the service, Instaunit will nonetheless allow you to force the format that entities are interpreted as by setting the `format` property to a content type.

```yaml
compare: semantic
format: application/json
```

The `format` property will override any value set in the `Content-Type` header for the purpose of semantic comparison. Again, this should only be used in unusual cases and a better solution to this problem is most likely to update your service to respond with correct headers.

### An Example Using Semantic Comparison

```yaml
-
  request:
    method: GET
    url: /
    basic-auth:
      username: APIKEY
      password: SECRET
    headers:
      Content-Type: application/json
      Accept: application/json
  
  response:
    status: 200
    headers:
      Content-Type: application/json
    compare: semantic
    entity: |
      {
        "status": "ok"
      }
```