Instaunit can run *mock services* for your programs to test against. **Mock services are HTTP REST services that match preconfigured requests and respond with predefined responses**.

Mock services can be run in parallel with a test suite to allow your program to interact with them. In this case your mock services are started before the test suite begins and are stopped after the test suite completes.

You can also run mock services on their own, in which case Instaunit will run the services indefinitely, until it is manually interrupted.

# An example mock service

Like test suites, mock services are defined by a YAML-based configuration format. By convention, mock services are defined in a file with the extension `*.mock.yaml`.

You can refer to a more [complete example service configuration](https://github.com/instaunit/instaunit/blob/master/example/mock.yml) in the `/examples` directory.

```yaml
# A mock endpoint that will respond for: `(GET|POST) /projects/*/detail`
- 
  # This is the route we will match
  endpoint:
    methods:
      - GET
      - POST
    path: /projects/*/detail
  
  # This is the response we send back
  response:
    status: 200
    headers:
      Content-Type: application/json; charset=utf-8
    entity: |
      {
        "color": "blue",
        "height": 100,
        "width": 50,
        "depth": 475,
        "in_stock": true
      }
```

## Running mock services

One or more mock services can be run by providing the path to the service configuration file and the address to bind the service to via the `-service` flag. A service is specified in the following form:

```
<bind_addr>=/path/to/service.mock.yml
```

For example, to bind the mock service to `localhost` on port `8000`, you would use:

```
localhost:8000=/path/to/service.mock.yml
```

If you don't want to bind to a specific interface, you can bind to any interface on a port by omitting the interface component, as in: `:8000`. You can provide the `-service` flag repeatedly to start a number of services in parallel bound to different addresses.

A full command to run two services would look like this:

```
$ instaunit -service :8001=/path/to/service1.mock.yml -service :8002=/path/to/service2.mock.yml
----> Service :8001 (/path/to/service1.mock.yml)
----> Service :8002 (/path/to/service2.mock.yml)
====> No tests; running services until we're interrupted...
```