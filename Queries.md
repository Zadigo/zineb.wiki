Like said previously, the majority of your interactions with the HTML page will be done through the ``HTMLResponse`` object.

This class implements some basic functionnalities that you can use through the course of your project.

Let's create a basic HTTP response:

```
from zineb.http.requests import HTTPRequest

request = HTTPRequest('http://example.co' resolved=False)
```

Requests, when created a not sent [or resolved] automatically the `_send` function is called. In that case, they are marked as being unresolved.

```
request._send()
request.html_response.html_page

    -> BeautifulSoup object
```

By using the `html_page` attribute, you can do all the classic querying that you would do with BeautifulSoup e.g. find, findall...

## Basic implementations

The `request.html_response` attribute provides some very basic functionalities that we will be reviewing below.

These three elements are generally the most common items retrieved when doing web scraping.

### Getting all the links

```
request.html_response.links

    -> [Link(url='http://example.com')]
```

In order to understand what the ``Link`` object represents, please read the [following section]() of this page.

### Getting all the images

```
request.html_response.images

    -> [Image(url='https://example.com/1.jpg')]
```

### Getting all the tables

```
request.html_response.tables

    -> [Table(url='https://example.com/1')]
```