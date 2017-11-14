# API File (`io`)

This section describes the GOOL Library File, dedicated to file managing.

The API Thread files are in the folders `gool/recognizer/xxx/io/` and `gool/generator/yyy/io/` where `xxx` is a platform of the input and `yyy` is a platform of the output.

## `io.GoolFile`

`io.GoolFile` : A class used to represent a file or a directory, it's similar to ``java.io.File``.

Its methods are:

* `boolean io.GoolFile.exists()`
* `boolean io.GoolFile.createNewFile()`
* `boolean io.GoolFile.deleteFile()`

## `io.GoolFileReader`

`io.GoolFileReader` : A class for reading character files, it's similar to ``java.io.FileReader`` .

## `io.GoolFileWriter`

`io.GoolFileWriter` : A class for writing character files, it's similar to ``java.io.FileWriter`` .

## `io.GoolBufferedReader`

`io.GoolBufferedReader` : A file reader class using a character buffer, it's similar to ``java.io.BufferedReader`` .

Its methods are:

* `int io.GoolBufferedReader.read()`
* `String io.GoolBufferedReader.readLine()`
* `void io.GoolBufferedReader.close()`

## `io.GoolBufferedWriter`

`io.GoolBufferedWriter` : A file writer class using a character buffer, it's similar to ``java.io.BufferedWriter`` .

Its methods are:

* `void io.GoolBufferedWriter.write(int car)`
* `void io.GoolBufferedWriter.write(String cars,int from,int lg)`
* `void io.GoolBufferedWriter.close()`

## `io.GoolDataInputStream`

`io.GoolDataInputStream` : A file reader class using a byte buffer, it's similar to ``java.io.DataInputStream`` .

Its methods are:

* `byte[] io.GoolDataInputStream.readBytes(int size)`

## `io.GoolDataOutputStream`

`io.GoolDataOutputStream` : A file writer class using a byte buffer, it's similar to ``java.io.DataOutputStream`` .

Its  methods are:

* `void io.GoolDataOutputStream.writeBytes(byte[] msg)`


# API Thread (`thread`)

This section describes the GOOL Library Thread, dedicated to concurrent threading.

The API Thread files are in the folders `gool/recognizer/xxx/thread/` and `gool/generator/yyy/thread/` where `xxx` is a platform of the input and `yyy` is a platform of the output.

## `thread.GoolThread`

`thread.GoolThread` : A thread class, it's similar to ``java.lang.Thread`` .

Its  methods are:

* `void thread.GoolThread.start()`
* `void thread.GoolThread.stop()`
* `void thread.GoolThread.suspend()`
* `void thread.GoolThread.interrupt()`
* `void thread.GoolThread.join()`

## `thread.GoolRunnable`

`thread.GoolRunnable` : A runnable interface, it's similar to ``java.lang.Runnable`` .

Its methods are:

* `void thread.GoolRunnable.run()`

## `thread.GoolSemaphore`:

`thread.GoolSemaphore` : A semaphore class, it's similar to ``java.util.concurrent.Semaphore`` .

Its methods are:

* `void thread.GoolSemaphore.acquire()`
* `void thread.GoolSemaphore.release()`

# API Network (`net`)

This section describes the GOOL Library Network, dedicated to network.

The API Network files are in the folders `gool/recognizer/xxx/net/` and `gool/generator/yyy/net/` where `xxx` is a platform of the input and `yyy` is a platform of the output. 

## `net.GoolInetAddress`

`net.GoolInetAddress` : A network address class, it's similar to ``java.net.InetAddress`` .

Its  methods are:

* `net.GoolInetAddress net.GoolInetAddress.getByName(String host)`
* `String net.GoolInetAddress.getHostName()`
* `String net.GoolInetAddress.getHostAddress()`

## `net.GoolDatagramSocket`

`net.GoolDatagramSocket` : A network upd socket class, it's similar to ``java.net.DatagramSocket`` .

## `net.GoolDatagramPacket`

`net.GoolDatagramPacket` : A network packet of socket class, it's similar to ``java.net.DatagramPacket`` .

Its  methods are:

* `net.GoolInetAddress net.GoolDatagramPacket.getAddress()`
* `byte[] net.GoolDatagramPacket.getData()`
* `int net.GoolDatagramPacket.getPort()`

## `net.GoolSocket`

`net.GoolSocket` : A network socket class, it's similar to ``java.net.Socket`` .

Its  methods are:

* `void net.GoolSocket.bind(net.GoolInetAddress adds)`
* `void net.GoolSocket.connect(net.GoolInetAddress adds)`
* `void net.GoolSocket.disconnect()`
* `io.GoolDataInputStream net.GoolSocket.getInputStream()`
* `io.GoolDataOutputStream net.GoolSocket.getOutputStream()`
* `net.GoolInetAddress net.GoolSocket.getInetAddress()`
* `void net.GoolSocket.close()`

## `net.GoolServerSocket`

`net.GoolServerSocket` : A network tcp socket class, it's similar to ``java.net.ServerSocket`` .

Its  methods are:

* `net.GoolSocket net.GoolServerSocket.accept()`
* `void net.GoolServerSocket.bind(net.GoolInetAddress adds)`
* `net.GoolInetAddress net.GoolServerSocket.getInetAddress()`
* `void net.GoolServerSocket.close()`

