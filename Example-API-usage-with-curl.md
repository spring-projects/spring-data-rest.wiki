# Example API usage with curl

Here is some example usage of the REST API with `curl`. First we'll add a `Family`:

    $ curl -X POST -v -d '{"surname" : "Doe"}' -H "Content-Type: application/json" http://localhost:8080/family

    HTTP/1.1 201 Created
    Location: http://localhost:8080/family/1
    Content-Length: 0

Now we'll add a `Person`:

    $ curl -X POST -v -d '{"name" : "John Doe"}' -H "Content-Type: application/json" http://localhost:8080/people

    HTTP/1.1 201 Created
    Location: http://localhost:8080/people/1
    Content-Length: 0

Now we'll add this person to the "Doe" family we added above:

    $ curl -X POST -v -d 'http://localhost:8080/people/1' -H "Content-Type: text/uri-list" http://localhost:8080/family/1/members

    HTTP/1.1 201 Created
    Content-Length: 0

Notice that we don't return a `Location` when we add items to a referenced collection because we can add N numbers of items (here we're just adding one) so the `Location` header wouldn't be very meaningful as you couldn't match which URL you POSTed with the corresponding URL in the header.

Now that we have some links created, let's query them so our user agent can keep track of them:

    $ curl -v http://localhost:8080/family/1/members

    HTTP/1.1 200 OK
    Content-Type: application/json
    Content-Length: 943

    {
      "links" : [ ],
      "content" : [ {
        "links" : [ {
          "rel" : "family.Family.members.Person",
          "href" : "http://localhost:8080/family/1/members/1"
        }, {
          "rel" : "peeps.Person.addresses",
          "href" : "http://localhost:8080/people/1/addresses"
        }, {
          "rel" : "peeps.Person.profiles",
          "href" : "http://localhost:8080/people/1/profiles"
        }, {
          "rel" : "self",
          "href" : "http://localhost:8080/people/1"
        } ],
        "name" : "John Doe"
      }, {
        "links" : [ {
          "rel" : "peeps.Person.addresses",
          "href" : "http://localhost:8080/people/2/addresses"
        }, {
          "rel" : "family.Family.members.Person",
          "href" : "http://localhost:8080/family/1/members/2"
        }, {
          "rel" : "peeps.Person.profiles",
          "href" : "http://localhost:8080/people/2/profiles"
        }, {
          "rel" : "self",
          "href" : "http://localhost:8080/people/2"
        } ],
        "name" : "Jane Doe"
      } ]
    }

We can continue adding other top-level entities by sending JSON data and can add links to referenced entities by sending `text/uri-list` data with the URIs to those other top-level entities.