Expressions are used to inject dynamic information into test cases. Instaunit expressions are implemented in [EPL](https://github.com/bww/epl) a tiny predicate language that looks and works a lot like most C-inspired languages.

Expressions can be used to reference other test cases, the environment, or generate random data.

# Builtin functions

| Name | Detail |
|------|--------|
| `std.RandomString(n)` | Generate a random, alphanumeric string of length `n`. |
| `std.RandomIdent()` | Generate a random, Docker-style identifier, in the form `adjective_name`; e.g., `frosty_hypatia`. |
| `std.RandomFirstName()` | Obtain a random given/first name from a U.S. Social Security Administration list of common names. |
| `std.RandomLastName()` | Obtain a random surname of a famous hacker or scientist (using the list of names from Docker). |
| `std.RandomPersonName()` | Obtain a random full person name. |
| `std.RandomCompanyName()` | Generate a fake company name. |

# Examples

Get the value of the `id` property from the response entity of a test case with the identifier `example`. The response must be JSON and have the correct `Content-Type`.

    ${example.response.value.id}

Get the `Content-Type` header value from the response of a test case with the identifier `example`.

    ${example.response.headers["Content-Type"]}

Get the value of the environment variable `USER`.

    ${env.USER}

Invoke the builtin function `RandomPersonName` to generate a random name.

    ${std.RandomPersonName()}
