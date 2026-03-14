# HTTPX

A next-generation HTTP client for Python.

---

[![Test Suite](https://github.com/encode/httpx/workflows/Test%20Suite/badge.svg)](https://github.com/encode/httpx/actions?query=workflow%3A%22Test+Suite%22)
[![Package](https://github.com/encode/httpx/workflows/Package/badge.svg)](https://github.com/encode/httpx/actions?query=workflow%3APackage)
[![Documentation Status](https://readthedocs.org/projects/httpx/badge/?version=stable)](https://www.encode.io/httpx/)
[![pypi](https://img.shields.io/pypi/v/httpx.svg)](https://pypi.org/project/httpx/)
[![conda](https://img.shields.io/conda/vn/conda-forge/httpx.svg)](https://anaconda.org/conda-forge/httpx)
[![Downloads](https://pepy.tech/badge/httpx)](https://pepy.tech/project/httpx)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

HTTPX is a fully featured HTTP client library for Python 3. It includes an integrated `asyncio` and `trio` support, HTTP/2 support, a simple and consistent API, and a large ecosystem of extensions.

## Key Features

- **Broad compatibility**: Python 3.8+.
- **Fully featured**: HTTP/1.1 and HTTP/2 support.
- **Async & Sync**: Both async and sync interfaces.
- **Streaming**: Streaming request and response bodies.
- **Timeouts**: Flexible timeout handling.
- **Authentication**: Digest, Basic, Bearer token authentication.
- **Cookies**: Cookie persistence.
- **Proxies**: HTTP/HTTPS/SOCKS proxy support.
- **Connection Pooling**: Connection pooling and keep-alive.
- **SSL**: SSL certificate verification.
- **Redirects**: Automatic redirect following.
- **Multipart**: Multipart file uploads.
- **JSON**: JSON request and response bodies.
- **WebSocket**: WebSocket support.

## Installation

Install with pip:

```bash
$ pip install httpx
```

Or install with conda:

```bash
$ conda install -c conda-forge httpx
```

## A Quick Example

### Using the synchronous API

```python
>>> import httpx
>>> r = httpx.get('https://www.example.org/')
>>> r
<Response [200 OK]>
>>> r.status_code
200
>>> r.headers['content-type']
'text/html; charset=UTF-8'
>>> r.text
'<!doctype html>\n<html>\n<head>\n<title>Example Domain</title>...'
```

### Using the asynchronous API

```python
>>> import httpx
>>> async def main():
...     async with httpx.AsyncClient() as client:
...         r = await client.get('https://www.example.org/')
...         print(r)
...
>>> import asyncio
>>> asyncio.run(main())
<Response [200 OK]>
```

## Documentation

Project documentation is available at [https://www.encode.io/httpx/](https://www.encode.io/httpx/).

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/encode/httpx/blob/master/.github/CONTRIBUTING.md) for more details.

## License

This project is licensed under the BSD-3-Clause License - see the [LICENSE.md](https://github.com/encode/httpx/blob/master/LICENSE.md) file for details.

---

## Related Projects

1. related project [aiohttp](https://github.com/aio-libs/aiohttp)
2. related project [requests](https://github.com/psf/requests)
