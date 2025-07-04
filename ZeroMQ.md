Zero MQ client.

```py
import logging

import zmq

from jsonrpcclient import Ok, parse_json, request_json

socket = zmq.Context().socket(zmq.REQ)
socket.connect("tcp://localhost:5000")
socket.send_string(request_json("ping"))
response = parse_json(socket.recv().decode())

# Python 3.10+ should use `match` syntax here
if isinstance(response, Ok):
    print(response.result)
else:
    logging.error(response.message)
```

Reference: [JSON-RPC in ZeroMQ](https://explodinglabs.github.io/jsonrpc/zeromq).