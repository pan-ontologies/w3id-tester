# w3id.org test suite

This repo contains a number of tools to support automated testing of 
the w3id.org redirection service.

There are two main parts to this suite: a container image for reproducing the
behaviour of w3id.org with altered configuration and a test-suite for running
tests against an endpoint.

**PLEASE NOTE**: the contents of this repo are not guaranteed to be stable.

You are welcome to use any parts of the repository; however, please be aware
that future updates may change behaviour without maintaining backwards
compatibility. We'll try not to break anything, but it could happen.

## Reproducing w3id.org

This repository contains the recipe for creating a container image that
reproduces the behaviour of w3id.org with the limitation that it only supports
URLs using an unencrypted transport (e.g., `http://example.org/`).  There is no
support for URLs that use an encrypted transport (e.g., `https://example.org/`).

The image is built automatically using a GitHub CI/CD workflow, and the result
is pushed to GHCR as a publically available image.  Therefore, anyone can use
this image directly, if they wish.

The image is available as: `ghcr.io/pan-ontologies/w3id-tester:main`.

The container expects inbound network traffic on port 80, and the web content to
be available at `/usr/local/apache2/htdocs`.

Here is an example command-line that runs the container.

```
docker run -it -p 3000:80 -v ~/git/w3id.org:/usr/local/apache2/htdocs ghcr.io/pan-ontologies/w3id-tester:main
```

With this command, the server will listen on port 3000 and uses a clone of the
w3id.org git repo that is available as the directory `git/w3id.org` under the
user's home directory.

The `run-image` script provides an example of how to run the container.  It
requires docker or podman (with docker emulation) is installed.  The script is
similar to the above command, but assumes the current directory is a git clone
of the w3id repository.

Here is a complete walk-through showing how to start the container.

```console
paul@pinion:~$ cd ~/git
paul@pinion:~/git$ git clone https://github.com/pan-ontologies/w3id-tester.git
Cloning into 'w3id-tester'...
remote: Enumerating objects: 28, done.
remote: Counting objects: 100% (28/28), done.
remote: Compressing objects: 100% (17/17), done.
remote: Total 28 (delta 8), reused 18 (delta 4), pack-reused 0 (from 0)
Receiving objects: 100% (28/28), 7.65 KiB | 3.83 MiB/s, done.
Resolving deltas: 100% (8/8), done.
paul@pinion:~/git$ git clone --depth 1 https://github.com/perma-id/w3id.org.git
Cloning into 'w3id.org'...
remote: Enumerating objects: 7821, done.
remote: Counting objects: 100% (7821/7821), done.
remote: Compressing objects: 100% (6532/6532), done.
remote: Total 7821 (delta 993), reused 5962 (delta 674), pack-reused 0 (from 0)
Receiving objects: 100% (7821/7821), 1.77 MiB | 3.18 MiB/s, done.
Resolving deltas: 100% (993/993), done.
paul@pinion:~/git$ cd w3id.org/
paul@pinion:~/git/w3id.org$ ../w3id-tester/run-image 
Emulate Docker CLI using podman. Create /etc/containers/nodocker to quiet msg.
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 192.168.178.40. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 192.168.178.40. Set the 'ServerName' directive globally to suppress this message
[Fri Jul 17 10:08:10.476930 2026] [mpm_event:notice] [pid 1:tid 1] AH00489: Apache/2.4.68 (Unix) configured -- resuming normal operations
[Fri Jul 17 10:08:10.476974 2026] [core:notice] [pid 1:tid 1] AH00094: Command line: 'httpd -D FOREGROUND'
```

Once the image is running, it is possible to exercise the redirection service
similar to the live w3id.org service.  Assuming the image is listening on port
3000 (as with the `run-image` script), the following demonstrates the
equivalent:

```console
paul@pinion:~$ curl -I https://w3id.org/examples/simple/
HTTP/1.1 302 Found
Date: Fri, 17 Jul 2026 10:13:11 GMT
Server: Apache/2.4.58 (Ubuntu)
Access-Control-Allow-Origin: *
Location: https://example.com/
Content-Length: 50
Strict-Transport-Security: max-age=15768000
Content-Type: text/html

paul@pinion:~$ curl -I http://localhost:3000/examples/simple/
HTTP/1.1 302 Found
Date: Fri, 17 Jul 2026 10:13:31 GMT
Server: Apache/2.4.68 (Unix)
Location: https://example.com/
Content-Type: text/html; charset=iso-8859-1

paul@pinion:~$ 
```

Although the response headers are not identical, the HTTP status code and
`Location` response header may be used for testing.

## Testing w3id.org

This repository also contains a framework for testing redirections from
w3id.org.  It is designed to work both with w3id.org itself and the above
container image.  The goal is to provide a way to build a suite of tests to
verify behaviour, both at w3id.org itself and (with the help of the container)
with any proposed changes.

The `test-redirection` script runs a series of tests, based on a supplied
configuration file.  The configuration file may be specified on the
command-line, or else `redirects.json` is used.

The script also accepts a base URL as the `-b` or `--base-url` command-line
option.  This is to support tests that check relative URLs, which allows the
same tests to be run against the container and against the w3id.org site.  If
the option is not specified then `https://w3id.org/` is used as the base URL.

So, `./test-redirection` runs the suite of tests defined in `redirection.json`
against the w3id.org service, while
`./test-redirection -b http://localhost:3000/` runs the same tests against the
above container, provided relative URLs are used.

### Running the test suite

When running the tests, the script provides feedback on the progress.

Here is an example report for a test:

```
[1] Running: w3id examples: simple example
    Source:   /examples/simple/
    Resolved: https://w3id.org/examples/simple/
    Header:   [Accept: */*]
    Header:   [User-Agent: test-redirection/0.0.1]
    ✅ PASS
       Status:   302
       Location: https://example.com/
```

Here is an example of the same test failing (an artifically created failure):

```
[1] Running: w3id examples: simple example
    Source:   /examples/simple/
    Resolved: https://w3id.org/examples/simple/
    Header:   [Accept: */*]
    Header:   [User-Agent: test-redirection/0.0.1]
    ❌ FAIL: Metadata mismatch
    Note:     w3id provided example redirection, may be used as a canary.
       Expected: 303 -> https://example.com/
       Got:      302 -> https://example.com/
```

At the end, the script provides a summary of the tests in the suite.  If there
were any failures then the total number of failures is reported.

The script exists with a return-code of 0 if all tests succeeded, or 1 if one or
more tests failed.

### Example test suite

This repository contains a file `check-w3id.json` that contains a series of
tests that verify some example redirections that w3id maintain.

This file provides a good example to show how tests are written.  To run these
tests against w3id.org, use the command `./test-redirection -c check-w3id.json`.
To run the same tests against a locally-running container, the command is
`./test-redirection -c check-w3id.json -b http://localhost:3000`.

The following shows an example of running the test suite against w3id.org.
Because the output is somewhat long, only the first and last test results are
shown.

```console
12:42 $ ./test-redirection -c check-w3id.json 
=========================================
 Starting Redirect Validation Test Suite 
 Config File: check-w3id.json
 Base URL:    https://w3id.org/
=========================================

[1] Running: w3id examples: simple example
    Source:   /examples/simple/
    Resolved: https://w3id.org/examples/simple/
    Header:   [Accept: */*]
    Header:   [User-Agent: test-redirection/0.0.1]
    ✅ PASS
       Status:   302
       Location: https://example.com/

[...]

[14] Running: w3id example: default response
    Source:   /example/
    Resolved: https://w3id.org/example/
    Header:   [Accept: */*]
    Header:   [User-Agent: test-redirection/0.0.1]
    ✅ PASS
       Status:   303
       Location: https://dgarijo.github.io/example/release/1.0.1/ontology.owl

=========================================
 Result: ALL PASSED
=========================================
```

### Writing tests

The test suite file (`redirections.json` by default) is a JSON array of JSON
objects, where each JSON object describes a single test.

The object is structured as simple key-value pairs, with the following supported
key:

  * **name**  [String] _optional_ a short label for the test.  This is shown
    when the test is run.
  * **description** [String] _optional_ a longer description for the test.  This
    is shown if the test fails.
  * **source_url** [String] _required_ the URL under test.  This may be an
    absolute- or a relative URL.  If a relative URL then it is resolved against
    the Base URL.  The Base URL may be specified on the command-line, otherwise
    `https://w3id.org/` is used.
  * **expected_status** [Integer] _required_ the expected HTTP status code from
    making an HTTP GET request.
  * **expected_location** [String] _required|optional_ If the test expects some
    kind of a redirection (300 <= expected_status < 400) then expected_location
    is required, otherwise the value is ignored and may be omitted.
  * **accept** [String] _optional_ the text to place in the `Accept` HTTP
    request header.  If not specified then `*/*` is used.
  * **user_agent** [String] _optional_ the text to place in the `User-Agent`
    HTTP request header.  If not specified then `test-redirection/0.0.1` is
    used.

The following JSON object is a complete example test definition.
```json
{
    "name": "w3id example: documentation",
    "description": "w3id provided example of redirection to documentation for current version.",
    "source_url": "/example/",
    "user_agent": "Mozilla/5.0 (test-redirection)",
    "expected_status": 303,
    "expected_location": "https://dgarijo.github.io/example/release/1.0.1/index-en.html"
}
```

If the test framework receives a redirection to an unexpected location then the
script will try again using the redirection location.  This will continue until
there is a redirection to the expected location, the response is not a
redirection or more than ten redirections take place.