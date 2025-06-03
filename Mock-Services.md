Instaunit can run *mock services* for your programs to test against. Mock services are just declarative HTTP REST services that are used to replace an actual dependency with a minimal, deterministic version of it for testing. Endpoints in a mock service match request patterns and respond with predefined responses. These response can include dynamic elements obtained from the request or the system.

## Running mock services
One or more services may be run in parallel with a test suite to allow your program to interact with them, replacing dependencies on actual services that your program would use under non-testing circumstances. In this case, your mock services are started before the test suite begins and are stopped after the test suite completes.

You can also one or more run mock services on their own so that another program can interact with them outside the context of a test suite. In this case Instaunit will run the services indefinitely, until it is manually interrupted.

# An example mock service
Like test suites, mock services are defined by a YAML-based configuration format. The following example illustrates the basic elements of a mock service. Refer to [`example/mock.yml`](https://github.com/instaunit/instaunit/blob/master/example/mock.yml) in this repo for a more complete example that illustrates the various capabilities of mock services.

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

You can try running a mock service by using an example from the root of this repo:

```sh
$ instaunit --service :9090=example/mock.yml --base-url 'http://localhost:9090' example/client.yml
----> Service :9090 (example/mock.yml)
====> client.yml
----> GET http://localhost:9090/projects/xZPaRnVL9m/detail (expect: 200/OK) @ client.yml:11
----> POST http://localhost:9090/users/6sfhosWjgv?admin=true&pretty=true (expect: 200/OK) @ client.yml:32

Finished in 5.846875ms.

PASS! All 2 tests passed.
```
