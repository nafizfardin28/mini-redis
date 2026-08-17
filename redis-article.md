# Building a miniature redis server in python

Redis looks simple from the outside: you send it a command, it sends back an answer. That simplicity is deceptive — underneath is a custom wire protocol, a single-threaded event loop, and a lot of careful engineering. I wanted to understand that "underneath" part, so I built a stripped-down version of Redis in Python: a real TCP server, a real client, and a real (if minimal) implementation of Redis's wire protocol.

This post walks through how it works.

## The goal

That meant three pieces:

- A **server** that accepts connections, parses commands, and executes them against an in-memory store.
- A **client** that can talk to it using the same protocol.
- A **protocol layer** shared by both server and client.

## Architecture

```
client.py   ----|

protocol.py ----| -RESP-style(decode/encode)

server.py   ----|

```

`server.py` the actual server that listens on TCP port(127.0.0.1:31337) and serves clients requests

`client.py` the main way to talk with the server

`protocol.py` the shared contract between server and client

## The wire protocol

Real Redis uses **RESP** (REdis Serialization Protocol)

My protocol handler follows the same idea, with one small addition:

```python
self.handlers = {
    b'+': self.handle_simple_string,
    b'-': self.handle_error,
    b':': self.handle_integer,
    b'$': self.handle_string,
    b'*': self.handle_array,
    b'%': self.handle_dict}
```

The first five map directly onto RESP's simple strings, errors, integers, bulk strings, and arrays. I added `%` as a dict type, since Redis proper doesn't need one at the protocol level but it's a convenient way to send structured responses without inventing an ad hoc format.

## The Server

```python

self.kv is the database for our project.
With the help of gevent the database understands the commands like GET,SET,DELETE,FLUSH,MGET,MSET and serves many clients concurrently.

    def get(self, key):
        return self._kv.get(key)

    def set(self, key, value):
        self._kv[key] = value
        return 1

    def delete(self, key):
        if key in self._kv:
            del self._kv[key]
            return 1
        return 0

    def flush(self):
        kvlen = len(self._kv)
        self._kv.clear()
        return kvlen

    def mget(self, *keys):
        return [self._kv.get(key) for key in keys]

    def mset(self, *items):
        pairs = list(zip(items[::2], items[1::2]))
        for key, value in pairs:
            self._kv[key] = value
        return len(pairs)

    def run(self):
        self._server.serve_forever()
```

## The client

The client mirrors the server's command set, but from the caller's side:

```python
class Client(object):
    def __init__(self, host='127.0.0.1', port=31337):
        self._protocol = ProtocolHandler()
        self._socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self._socket.connect((host, port))
        self._fh = self._socket.makefile('rwb')

    def execute(self, *args):
        self._protocol.write_response(self._fh, args)
        resp = self._protocol.handle_request(self._fh)
        if isinstance(resp, Error):
            raise CommandError(resp.message)
        return resp
```

Every command — `get`, `set`, `delete`, `mget`, `mset`, `flush` — is just `execute()` with a different first argument. Sending a command means encoding `('SET', 'foo', 'bar')` as a RESP array, and the server's `get_response` unpacks that array back into a command name plus arguments. Using the exact same encode/decode path in both directions is what keeps client and server honest with each other.

## Testing the Server

```python
from client import Client

c = Client()
c.set('name', 'redis-clone')
c.get('name')          # b'redis-clone'
c.mset('a', '1', 'b', '2')
c.mget('a', 'b')        # [b'1', b'2']
c.delete('name')        # 1
c.flush()                # number of keys cleared
```

Under the hood, `c.set('name', 'redis-clone')` is serialized as a RESP array, sent over a TCP socket, parsed byte-by-byte on the server, dispatched through the command table, applied to a plain Python dict, and the result re-serialized back across the same socket. Nothing about that path is hidden — which was the point.