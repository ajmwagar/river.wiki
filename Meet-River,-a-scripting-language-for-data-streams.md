Welcome to the river wiki!

On this page, we're going to cover some of the high-level concepts of the River language.

The main concept's we'll talk about are:
- Streams
- Binds
- Pipes
- Splits


# Streams

In River, almost everything is an asynchronous stream. A stream can be readable & writable, read-only, or write-only. For example, `io.stdin` is read-only, while `io.stdout`and `io.stderr` are write-only. Another example is a network socket (i.e. `net.udp.sock`) which can be read, and written to.

The way you read & write from a stream is by using the flow (`>`) operator.

Here is a simple example:
```
#   Read > Write
io.stdin > io.stdout
```
This flow streams `STDIN` to `STDOUT`.

# Binds

By default, the data streamed through the flow operator is anonymous. But you can bind it to a variable using the bind (`>=`) operator.

```
io.stdout >= in
in > io.stdout
```

# Pipes

In River, functions are called pipes. They're anonymous by default unless you bind them to a name.

Here is an example of a pipe that steams the data through it to io.stdout. Notice how we also return the data, to read from the pipe.
```
use encode
# This binds the stream coming into the pipe as "stream"
# The parentheses open up a new scope, 
# which lets us run multiple pipes inside the logger pipe.
stream :> (
 stream > io.stdout
 return stream
) >= logger

data > logger > encode.base64 > logger >= data_b64
```

# Splits

**TODO**
