# qt-udp-sender

A small Qt desktop tool for testing UDP links. One copy sends a stream of
numbered packets at a chosen speed; another copy listens and counts how many
packets arrived, how many were lost and how many arrived damaged (each packet
carries a number and a checksum).

Useful when you need to check a network channel, such as a radio link or a VPN,
before running real traffic over it.

![qt-udp-sender window](udp-sender.jpg)

## How to use

1. On the receiving machine: enter the port and press **Listen**.
2. On the sending machine: enter the receiver's host and port, set the speed
   in Mbit/s and press **Send**.
3. Watch the counters: received, damaged (bad checksum) and lost packets.

## Build

Needs Qt 5 (Widgets, Network) and CMake 3.5+.

```sh
cmake -B build -DCMAKE_PREFIX_PATH=/path/to/Qt/5.x/gcc_64
cmake --build build
```

Set `CMAKE_PREFIX_PATH` to your Qt installation; the paths in
`CMakeLists.txt` are only defaults.

## License

[MIT](LICENSE)
