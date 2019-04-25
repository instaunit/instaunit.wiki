Instaunit can run *mock services* for your programs to test against. **Mock services are HTTP REST services that match preconfigured requests and respond with predefined responses**.

Mock services can be run in parallel with a test suite to allow your program to interact with them. In this case your mock services are started before the test suite begins and are stopped after the test suite completes. You can also run mock services on their own, in which case Instaunit will run the services indefinitely, until it is manually interrupted.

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

## Running a mock service

Mock services can be run by providing the path to the service configuration file and the address to bind the service to with the `-service` flag. This is specified in the following form:

```
<bind_addr>=/path/to/service.mock.yml
```

For example, to bind the mock service to `localhost` on port `8000`, you would use:

```
localhost:8000=/path/to/service.mock.yml
```

Or to bind to any interface on port `8000` you can use `:8000`. A full command to run a service would look like this:

```
$ instaunit -service :8000=/path/to/service.mock.yml
----> Service :8000 (/path/to/service.mock.yml)
====> No tests; running services until we're interrupted...
```
