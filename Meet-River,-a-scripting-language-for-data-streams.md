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
> This script streams `STDIN` to `STDOUT`.

# Binds

By default, the data streamed through the flow operator is anonymous. But you can bind it to a variable using the bind (`>=`) operator.

```
io.stdout >= in
in > io.stdout
```
> This script pipes `STDIN` to `STDOUT` (with a bind as an example)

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
> This script takes in data from `STDIN` prints it, then encodes it to Base64 and prints it again.

# Splits

A split will take a stream and asynchronous process parts of it. If a pipe returns an array of data, then you can use the split (`|`) operator to iterate over it in parallel. Once you've finished iterating over a split, you can use the funnel (`|>`) operator, or funnel-bind (`|>=`) operator to turn the split back into an array.

For example:
```
use split, hash, join

io.stdin > split.lines >= paths
paths | io.file.open > hash.sha1 |>= hashes

(paths, hashes) > join.zip > io.stdout
```
> This script takes in a list of files from `STDIN` opens them, saves the hash of their content, and prints "\<path\> \<hash\>" to `STDOUT`

