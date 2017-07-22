**Instaunit** allows you to write tests declaratively in a simple [YAML](https://en.wikipedia.org/wiki/YAML)-based document format by defining the request that it should make and the response it should expect.

## As simple as it gets
At its simplest, a test only needs a couple elements to be useful.

```yaml
-
  request:
    method: GET
    url: https://www.google.com/
  response:
    status: 200
```

Running the above produces output that looks something like this (but a bit more colorful).

```
$ instaunit test.yml 
====> test.yml (Some Example Tests)
----> GET https://www.google.com/

Finished in 169.10156ms.

PASS! The test passed.
```

If the test were to fail, say because we expected a different status code, we'd get something like the following. The specific problem is described and Instaunit prints out the entire request and response to help with debugging the problem.

```
[ brian@brooklyn:~/Development/Products/Instaunit/instaunit ] ./bin/instaunit example/test.yml 
====> test.yml (Some Example Tests)
----> GET https://www.google.com/
        #1 Unexpected status code:
             expected: (int) 400
               actual: (int) 200

      > GET / HTTP/1.1
      > Host: www.google.com
      > 
      * 
      < HTTP/2.0 200 OK
      < Expires: -1
      < Cache-Control: private, max-age=0
      < Content-Type: text/html; charset=ISO-8859-1
      < P3p: CP="This is not a P3P policy! See https://www.google.com/support/accounts/answer/151657?hl=en for more info."
      < Set-Cookie: NID=108=tmwu4AtoqK-Zu6uJeDqFxvbzVO5wj7P5yDJLFyo8yJ56m_0dn4z-agDPfd8t2vizKL99kZebMNwE-4jH-1f6pEqGlb2YL-artLSXsALMf94XPVP3zieuXKHEDcQFCko_; expires=Sun, 21-Jan-2018 03:53:44 GMT; path=/; domain=.google.com; HttpOnly
      < Alt-Svc: quic=":443"; ma=2592000; v="39,38,37,36,35"
      < Date: Sat, 22 Jul 2017 03:53:44 GMT
      < Server: gws
      < X-Xss-Protection: 1; mode=block
      < X-Frame-Options: SAMEORIGIN
      < 
      < <!doctype html><html itemscope="" itemtype="http://schema.org/WebPage" lang="en"><head>
      [ Response data truncated for legiblity... ]

Finished in 173.163733ms.

FAIL! 1 of 1 tests failed.
```