RFC 9110
HTTP Semantics
https://www.rfc-editor.org/rfc/rfc9110

# Web resources (URI/URL/URN, Media Types)

The target of an HTTP request is called a "resource", whose nature isn't defined further; it can be a document, a photo, or anything else. Each resource is identified by a Uniform Resource Identifier(URI) used throughout HTTP for identifying resources.

## URI

A URI (Uniform Resource Identifier) is a string that refers to a resource.

The most common are URLs, which identify the resource by giving its location on the Web. URNs, by contrast, refer to a resource by a name, in a given namespace, such as the ISBN of a book.

### URLs

The most common form of URI is the Uniform Resource Locator (URL), which is known as the web address.

```
https://developer.mozilla.org
https://developer.mozilla.org/en-US/docs/Learn/
https://developer.mozilla.org/en-US/search?q=URL
```

A URL is composed of different parts, some mandatory and others are optional. A more complex example might look like this:
```
http://www.example.com:80/path/to/myfile.html?key1=value1&key2=value2#SomewhereInTheDocument
```

### URNs

A Uniform Resource Name (URN) is a URI that identifies a resource by name in a particular namespace.
```
urn:isbn:9780141036144
urn:ietf:rfc:7230
```

The two URNs correspond to
* the book Nineteen Eighty-Four by George Orwell,
* the IETF specification 7230, Hypertext Transfer Protocol (HTTP/1.1): Message Syntax and Routing.

### Syntax of Uniform Resource Identifiers (URIs)

**Scheme or protocol**

**http://** is the protocol. It indicates which protocol the browser must use. Usually it is the HTTP protocol or its secured version, HTTPS. The Web requires one of these two, but browsers also know how to handle other protocols such as mailto: (to open a mail client) or ftp: to handle a file transfer, so don't be surprised if you see such protocols. Common schemes are:
* file | Host-specific file names
* ftp | File Transfer Protocol
* http/https | Hyper text transfer protocol (Secure)
* javascript | URL-embedded JavaScript code
* mailto | Electronic mail address
* ssh | Secure shell
* tel | telephone
* urn | Uniform Resource Names
* view-source | Source code of the resource
* ws/wss | WebSocket connections (Secure)

**Authority**

**www.example.com** is the domain name or authority that governs the namespace. It indicates which Web server is being requested. Alternatively, it is possible to directly use an IP address, but because it is less convenient, it is not often used on the Web.

**Port**

**:80** is the port in this instance. It indicates the technical "gate" used to access the resources on the web server. It is usually omitted if the web server uses the standard ports of the HTTP protocol (80 for HTTP and 443 for HTTPS) to grant access to its resources. Otherwise, it is mandatory.

**Path**

**/path/to/myfile.html** is the path to the resource on the Web server. In the early days of the Web, a path like this represented a physical file location on the Web server. Nowadays, it is mostly an abstraction handled by Web servers without any physical reality.

**Query**

**?key1=value1&key2=value2** are extra parameters provided to the Web server. Those parameters are a list of key/value pairs separated with the & symbol. The Web server can use those parameters to do extra stuff before returning the resource to the user. Each Web server has its own rules regarding parameters, and the only reliable way to know how a specific Web server is handling parameters is by asking the Web server owner.

**Fragment**

**#SomewhereInTheDocument** is an anchor to another part of the resource itself. An anchor represents a sort of "bookmark" inside the resource, giving the browser the directions to show the content located at that "bookmarked" spot. On an HTML document, for example, the browser will scroll to the point where the anchor is defined; on a video or audio document, the browser will try to go to the time the anchor represents. It is worth noting that the part after the #, also known as the fragment identifier, is never sent to the server with the request.

### Usage notes

When using URLs in HTML content, you should generally only use a few of these URL schemes. When referring to subresources — that is, files that are being loaded as part of a larger document — you should only use the HTTP and HTTPS schemes. Increasingly, browsers are removing support for using FTP to load subresources, for security reasons.

FTP is still acceptable at the top level (such as typed directly into the browser's URL bar, or the target of a link), although some browsers may delegate loading FTP content to another application.

**Examples**
```
https://developer.mozilla.org/en-US/docs/Learn
tel:+1-816-555-1212
git@github.com:mdn/browser-compat-data.git
ftp://example.org/resource.txt
urn:isbn:9780141036144
mailto:help@supercyberhelpdesk.info
```

## Media Types

HTTP media types, also known as MIME types, are a way to specify the format of data being transferred over the internet using the HTTP protocol. MIME stands for Multipurpose Internet Mail Extensions, and the format is used not just for email, but for HTTP too.

HTTP media types are identified by a string called a MIME type or content type, which is sent in the HTTP headers along with the data being transferred. This allows the recipient to know how to interpret the data, and what kind of software or application to use to handle it.

Some common HTTP media types include:
* text/html (HTML document)
* application/json (JSON data)
* application/xml (XML data)
* image/png (PNG image)
* audio/mpeg (MP3 audio)

There are many other HTTP media types for various kinds of data, and new ones can be defined as needed. It's important to use the correct media type for your data to ensure that it can be properly handled and interpreted by the recipient.

# HTTP request methods

HTTP defines a set of request methods to indicate the desired action to be performed for a given resource. Although they can also be nouns, these request methods are sometimes referred to as HTTP verbs. Each of them implements a different semantic, but some common features are shared by a group of them: e.g. a request method can be safe, idempotent, or cacheable.

## GET

The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.

## HEAD

The HEAD method asks for a response identical to a GET request, but without the response body.

## POST

The POST method submits an entity to the specified resource, often causing a change in state or side effects on the server.

## PUT

The PUT method replaces all current representations of the target resource with the request payload.

## DELETE

The DELETE method deletes the specified resource.

## CONNECT

The CONNECT method establishes a tunnel to the server identified by the target resource.

## OPTIONS

The OPTIONS method describes the communication options for the target resource.

## TRACE

The TRACE method performs a message loop-back test along the path to the target resource.

## PATCH

The PATCH method applies partial modifications to a resource.

# HTTP Status codes

The status codes listed below are defined in this specification. The reason phrases listed here are only recommendations — they can be replaced by local equivalents or left out altogether without affecting the protocol.

Responses with status codes that are defined as heuristically cacheable (e.g., 200, 203, 204, 206, 300, 301, 308, 404, 405, 410, 414, and 501 in this specification) can be reused by a cache with heuristic expiration unless otherwise indicated by the method definition or explicit cache controls [CACHING]; all other status codes are not heuristically cacheable.

Additional status codes, outside the scope of this specification, have been specified for use in HTTP. All such status codes ought to be registered within the "Hypertext Transfer Protocol (HTTP) Status Code Registry"

## Informational 1xx

The 1xx (Informational) class of status code indicates an interim response for communicating connection status or request progress prior to completing the requested action and sending a final response. Since HTTP/1.0 did not define any 1xx status codes, a server MUST NOT send a 1xx response to an HTTP/1.0 client.

A 1xx response is terminated by the end of the header section; it cannot contain content or trailers.

A client MUST be able to parse one or more 1xx responses received prior to a final response, even if the client does not expect one. A user agent MAY ignore unexpected 1xx responses.

A proxy MUST forward 1xx responses unless the proxy itself requested the generation of the 1xx response. For example, if a proxy adds an "Expect: 100-continue" header field when it forwards a request, then it need not forward the corresponding 100 (Continue) response(s).

## Successful 2xx

The 2xx (Successful) class of status code indicates that the client's request was successfully received, understood, and accepted.

## Redirection 3xx

The 3xx (Redirection) class of status code indicates that further action needs to be taken by the user agent in order to fulfill the request. There are several types of redirects:
* Redirects that indicate this resource might be available at a different URI, as provided by the Location header field, as in the status codes 301 (Moved Permanently), 302 (Found), 307 (Temporary Redirect), and 308 (Permanent Redirect).
* Redirection that offers a choice among matching resources capable of representing this resource, as in the 300 (Multiple Choices) status code.
* Redirection to a different resource, identified by the Location header field, that can represent an indirect response to the request, as in the 303 (See Other) status code.
* Redirection to a previously stored result, as in the 304 (Not Modified) status code.

Note: In HTTP/1.0, the status codes 301 (Moved Permanently) and 302 (Found) were originally defined as method-preserving ([HTTP/1.0], Section 9.3) to match their implementation at CERN; 303 (See Other) was defined for a redirection that changed its method to GET. However, early user agents split on whether to redirect POST requests as POST (according to then-current specification) or as GET (the safer alternative when redirected to a different site). Prevailing practice eventually converged on changing the method to GET. 307 (Temporary Redirect) and 308 (Permanent Redirect) [RFC7538] were later added to unambiguously indicate method-preserving redirects, and status codes 301 and 302 have been adjusted to allow a POST request to be redirected as GET.

If a Location header field (Section 10.2.2) is provided, the user agent MAY automatically redirect its request to the URI referenced by the Location field value, even if the specific status code is not understood. Automatic redirection needs to be done with care for methods not known to be safe, as defined in Section 9.2.1, since the user might not wish to redirect an unsafe request.

When automatically following a redirected request, the user agent SHOULD resend the original request message with the following modifications:
Replace the target URI with the URI referenced by the redirection response's Location header field value after resolving it relative to the original request's target URI.

Remove header fields that were automatically generated by the implementation, replacing them with updated values as appropriate to the new request. This includes:
* Connection-specific header fields (see Section 7.6.1),
* Header fields specific to the client's proxy configuration, including (but not limited to) Proxy-Authorization,
* Origin-specific header fields (if any), including (but not limited to) Host,
* Validating header fields that were added by the implementation's cache (e.g., If-None-Match, If-Modified-Since), and
* Resource-specific header fields, including (but not limited to) Referer, Origin, Authorization, and Cookie.
* Consider removing header fields that were not automatically generated by the implementation (i.e., those present in the request because they were added by the calling context) where there are security implications; this includes but is not limited to Authorization and Cookie.
* Change the request method according to the redirecting status code's semantics, if applicable.
* If the request method has been changed to GET or HEAD, remove content-specific header fields, including (but not limited to) Content-Encoding, Content-Language, Content-Location, Content-Type, Content-Length, Digest, Last-Modified.

A client SHOULD detect and intervene in cyclical redirections (i.e., "infinite" redirection loops).

Note: An earlier version of this specification recommended a maximum of five redirections ([RFC2068], Section 10.3). Content developers need to be aware that some clients might implement such a fixed limitation.

## Client Error 4xx

The 4xx (Client Error) class of status code indicates that the client seems to have erred. Except when responding to a HEAD request, the server SHOULD send a representation containing an explanation of the error situation, and whether it is a temporary or permanent condition. These status codes are applicable to any request method. User agents SHOULD display any included representation to the user.

## Server Error 5xx

The 5xx (Server Error) class of status code indicates that the server is aware that it has erred or is incapable of performing the requested method. Except when responding to a HEAD request, the server SHOULD send a representation containing an explanation of the error situation, and whether it is a temporary or permanent condition. A user agent SHOULD display any included representation to the user. These status codes are applicable to any request method.

# HTTP Message structure

**HTTP messages** are how data is exchanged between a server and a client. There are two types of messages: requests sent by the client to trigger an action on the server, and responses, the answer from the server.

HTTP messages are composed of textual information encoded in ASCII, and span over multiple lines. In HTTP/1.1, and earlier versions of the protocol, these messages were openly sent across the connection. In HTTP/2, the once human-readable message is now divided up into HTTP frames, providing optimization and performance improvements.

HTTP requests, and responses, share similar structure and are composed of:
* A start-line describing the requests to be implemented, or its status of whether successful or a failure. This start-line is always a single line.
* An optional set of HTTP headers specifying the request, or describing the body included in the message.
* A blank line indicating all meta-information for the request has been sent.
* An optional body containing data associated with the request (like content of an HTML form), or the document associated with a response. The presence of the body and its size is specified by the start-line and HTTP headers.

The start-line and HTTP headers of the HTTP message are collectively known as the head of the requests, whereas its payload is known as the body.
## HTTP Requests

### Start line

HTTP requests are messages sent by the client to initiate an action on the server. Their start-line contain three elements:
1. An HTTP method, a verb (like GET, PUT or POST) or a noun (like HEAD or OPTIONS), that describes the action to be performed. For example, GET indicates that a resource should be fetched or POST means that data is pushed to the server (creating or modifying a resource, or generating a temporary document to send back).
1. The request target, usually a URL, or the absolute path of the protocol, port, and domain are usually characterized by the request context. The format of this request target varies between different HTTP methods. It can be 
* An absolute path, ultimately followed by a '?' and query string. This is the most common form, known as the origin form, and is used with GET, POST, HEAD, and OPTIONS methods.
```
 POST / HTTP/1.1
 GET /background.png HTTP/1.0
 HEAD /test.html?query=alibaba HTTP/1.1
 OPTIONS /anypage.html HTTP/1.0
```
* A complete URL, known as the absolute form, is mostly used with GET when connected to a proxy.
```
 GET https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages HTTP/1.1
```
* The authority component of a URL, consisting of the domain name and optionally the port (prefixed by a ':'), is called the authority form. It is only used with CONNECT when setting up an HTTP tunnel.
```
CONNECT developer.mozilla.org:80 HTTP/1.1
``` 
* The asterisk form, a simple asterisk ('*') is used with OPTIONS, representing the server as a whole.
```
OPTIONS * HTTP/1.1
```
3. The HTTP version, which defines the structure of the remaining message, acting as an indicator of the expected version to use for the response.

### Headers

**HTTP headers** from a request follow the same basic structure of an HTTP header: a case-insensitive string followed by a colon (':') and a value whose structure depends upon the header. The whole header, including the value, consists of one single line, which can be quite long.

Many different headers can appear in requests. They can be divided in several groups:
* General headers, like Via, apply to the message as a whole.
* Request headers, like User-Agent or Accept, modify the request by specifying it further (like Accept-Language), by giving context (like Referer), or by conditionally restricting it (like If-None).
* Representation headers like Content-Type that describe the original format of the message data and any encoding applied (only present if the message has a body).

### Body
The final part of the request is its **body**. Not all requests have one: requests fetching resources, like GET, HEAD, DELETE, or OPTIONS, usually don't need one. Some requests send data to the server in order to update it: as often the case with POST requests (containing HTML form data).

Bodies can be broadly divided into two categories:
* Single-resource bodies, consisting of one single file, defined by the two headers: Content-Type and Content-Length.
* Multiple-resource bodies, consisting of a multipart body, each containing a different bit of information. This is typically associated with HTML Forms.

## HTTP Responses

### Status line

The start line of an HTTP response, called the status line, contains the following information:

The protocol version, usually HTTP/1.1.
* A status code, indicating success or failure of the request. Common status codes are 200, 404, or 302
* A status text. A brief, purely informational, textual description of the status code to help a human understand the HTTP message.
* A typical status line looks like: HTTP/1.1 404 Not Found.

### Headers

**HTTP headers** from a request follow the same basic structure of an HTTP header: a case-insensitive string followed by a colon (':') and a value whose structure depends upon the header. The whole header, including the value, consists of one single line, which can be quite long.

Many different headers can appear in responses. They can be divided in several groups:
* General headers, like Via, apply to the message as a whole.
* Response headers, like Vary and Accept-Ranges, give additional information about the server which doesn't fit in the status line..
* Representation headers like Content-Type that describe the original format of the message data and any encoding applied (only present if the message has a body).

### Body

The last part of a response is the body. Not all responses have one: responses with a status code that sufficiently answers the request without the need for corresponding payload (like 201 Created or 204 No Content) usually don't.

Bodies can be broadly divided into three categories:
* Single-resource bodies, consisting of a single file of known length, defined by the two headers: Content-Type and Content-Length.
* Single-resource bodies, consisting of a single file of unknown length, encoded by chunks with Transfer-Encoding set to chunked.
* Multiple-resource bodies, consisting of a multipart body, each containing a different section of information. These are relatively rare.

## HTTP/2 Frames

HTTP/1.x messages have a few drawbacks for performance:
* Headers, unlike bodies, are uncompressed.
* Headers are often very similar from one message to the next one, yet still repeated across connections.
* No multiplexing can be done. Several connections need opening on the same server: and warm TCP connections are more efficient than cold ones.

**HTTP/2** introduces an extra step: it divides HTTP/1.x messages into frames which are embedded in a stream. Data and header frames are separated, which allows header compression. Several streams can be combined together, a process called multiplexing, allowing more efficient use of underlying TCP connections.

HTTP frames are now transparent to Web developers. This is an additional step in HTTP/2, between HTTP/1.1 messages and the underlying transport protocol. No changes are needed in the APIs used by Web developers to utilize HTTP frames; when available in both the browser and the server, HTTP/2 is switched on and used.

HTTP messages are the key in using HTTP; their structure is simple, and they are highly extensible. The HTTP/2 framing mechanism adds a new intermediate layer between the HTTP/1.x syntax and the underlying transport protocol, without fundamentally modifying it: building upon proven mechanisms.