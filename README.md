# Awesome Communication Systems

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources for communication systems — covering protocols, libraries, real-time tools, messaging infrastructure, IoT communication, security, courses, research papers, and communities.

## Contents

- [Protocols and Standards](#protocols-and-standards)
- [Libraries and Frameworks](#libraries-and-frameworks)
- [Real-Time Communication](#real-time-communication)
- [Messaging Systems](#messaging-systems)
- [IoT and Embedded Communication](#iot-and-embedded-communication)
- [Security and Encryption](#security-and-encryption)
- [Books and Courses](#books-and-courses)
  - [Books](#books)
  - [Courses](#courses)
- [Research Papers](#research-papers)
- [Communities](#communities)

## Protocols and Standards

Foundational communication protocols and official specifications.

- [CoAP (RFC 7252)](https://datatracker.ietf.org/doc/html/rfc7252) - Constrained Application Protocol designed for resource-constrained IoT devices over UDP.
- [gRPC](https://grpc.io/) - High-performance, open-source universal RPC framework using HTTP/2 and Protocol Buffers.
- [HTTP/3 (RFC 9114)](https://datatracker.ietf.org/doc/html/rfc9114) - Third major version of HTTP built over QUIC for lower latency and connection migration.
- [MQTT (OASIS Standard)](https://mqtt.org/) - Lightweight publish-subscribe messaging protocol designed for constrained devices and low-bandwidth networks.
- [QUIC (RFC 9000)](https://datatracker.ietf.org/doc/html/rfc9000) - Multiplexed transport protocol built on UDP that underpins HTTP/3.
- [SIP (RFC 3261)](https://datatracker.ietf.org/doc/html/rfc3261) - Session Initiation Protocol for signalling and controlling multimedia communication sessions.
- [WebRTC](https://webrtc.org/) - Open standard enabling real-time audio, video, and data communication directly between browsers and devices.
- [WebSocket (RFC 6455)](https://datatracker.ietf.org/doc/html/rfc6455) - Protocol providing full-duplex communication over a single TCP connection for web applications.
- [XMPP (RFC 6120)](https://datatracker.ietf.org/doc/html/rfc6120) - Extensible Messaging and Presence Protocol for open, decentralised real-time messaging.

## Libraries and Frameworks

Open-source SDKs, toolkits, and frameworks for building communication applications.

- [Agora SDK](https://github.com/AgoraIO) - Cross-platform real-time audio, video, and messaging SDK for live interactive applications.
- [coturn](https://github.com/coturn/coturn) - Free open-source implementation of TURN and STUN server for WebRTC NAT traversal.
- [Doubango Telecom](https://github.com/DoubangoTelecom/doubango) - Open-source IMS/LTE framework implementing SIP, RTP, and WebRTC for embedded and mobile platforms.
- [gst-plugins-bad](https://gitlab.freedesktop.org/gstreamer/gstreamer) - GStreamer plugin collection covering RTP, WebRTC, and a wide range of media transport formats.
- [libwebsockets](https://github.com/warmcat/libwebsockets) - Lightweight C library for WebSocket, HTTP, and MQTT client and server applications.
- [Linphone SDK](https://github.com/BelledonneCommunications/linphone-sdk) - Open-source SIP voice and video call library supporting WebRTC and encryption.
- [PJSIP](https://github.com/pjsip/pjproject) - Portable open-source SIP, media, and NAT traversal library written in C.
- [Socket.IO](https://github.com/socketio/socket.io) - Bidirectional event-based communication library built on top of WebSocket with fallback support.
- [ZeroMQ](https://github.com/zeromq/libzmq) - High-performance asynchronous messaging library acting as a concurrency framework for distributed applications.

## Real-Time Communication

Media servers, selective forwarding units (SFUs), and tools for real-time audio and video.

- [FreeSWITCH](https://github.com/signalwire/freeswitch) - Scalable open-source telephony platform for routing and interconnecting voice, video, and text communications.
- [Janus Gateway](https://github.com/meetecho/janus-gateway) - Open-source WebRTC server by Meetecho featuring a plugin architecture for video rooms, SIP, and streaming.
- [Jitsi Meet](https://github.com/jitsi/jitsi-meet) - Fully encrypted, 100% open-source video conferencing solution deployable on your own infrastructure.
- [Jitsi Videobridge](https://github.com/jitsi/jitsi-videobridge) - WebRTC-compatible SFU that enables highly scalable video routing without transcoding.
- [Kurento Media Server](https://github.com/Kurento/kurento) - Open-source media server providing advanced WebRTC, recording, and transcoding capabilities.
- [LiveKit](https://github.com/livekit/livekit) - Open-source WebRTC SFU with SDKs for audio, video, and data rooms built for scale.
- [mediasoup](https://github.com/versatica/mediasoup) - Cutting-edge WebRTC SFU for Node.js and Rust with low latency and minimal CPU footprint.
- [OpenSIPS](https://github.com/OpenSIPS/opensips) - Highly flexible open-source SIP proxy and server for scalable VoIP platforms.
- [RTPEngine](https://github.com/sipwise/rtpengine) - High-performance SIP-media proxy for recording, transcoding, and forwarding RTP streams.

## Messaging Systems

Asynchronous message brokers, event-streaming platforms, and queue systems.

- [ActiveMQ](https://github.com/apache/activemq) - Apache's popular multi-protocol message broker supporting JMS, AMQP, STOMP, MQTT, and WebSocket.
- [Apache Kafka](https://github.com/apache/kafka) - Distributed event streaming platform used for high-throughput, fault-tolerant, real-time data pipelines.
- [Apache Pulsar](https://github.com/apache/pulsar) - Cloud-native distributed messaging and streaming platform with multi-tenancy and geo-replication.
- [EMQX](https://github.com/emqx/emqx) - Highly scalable open-source MQTT broker designed for IoT and industrial messaging at scale.
- [Mosquitto](https://github.com/eclipse/mosquitto) - Eclipse Foundation's lightweight MQTT broker suitable for low-power sensors up to full servers.
- [NATS](https://github.com/nats-io/nats-server) - Simple, secure, and high-performance open-source messaging system for cloud-native applications.
- [RabbitMQ](https://github.com/rabbitmq/rabbitmq-server) - Widely deployed open-source message broker supporting AMQP, MQTT, STOMP, and WebSocket.
- [Redis Streams](https://github.com/redis/redis) - Append-only log data structure in Redis used for lightweight message streaming between services.
- [VerneMQ](https://github.com/vernemq/vernemq) - High-performance, distributed MQTT message broker built on Erlang/OTP.

## IoT and Embedded Communication

Protocols, tools, and libraries tailored for IoT devices and embedded systems.

- [Arduino MQTT](https://github.com/knolleary/pubsubclient) - Simple publish-subscribe MQTT client library for Arduino microcontrollers.
- [Contiki-NG](https://github.com/contiki-ng/contiki-ng) - Open-source OS for the IoT featuring IEEE 802.15.4, 6LoWPAN, CoAP, and MQTT stacks.
- [Eclipse Californium](https://github.com/eclipse-californium/californium) - Leading open-source Java/Cf CoAP framework for constrained IoT devices.
- [ESP-IDF](https://github.com/espressif/esp-idf) - Espressif's official IoT development framework with built-in Wi-Fi, Bluetooth, MQTT, and HTTP/S stacks.
- [LoRaWAN Specification](https://resources.lora-alliance.org/home) - LoRa Alliance's open specification for low-power wide-area IoT communication.
- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) - Portable C-language TLS and cryptographic library for embedded and IoT systems.
- [RIOT OS](https://github.com/RIOT-OS/RIOT) - Real-time operating system for IoT devices supporting 6LoWPAN, CoAP, MQTT-SN, and LoRaWAN.
- [wolfSSL](https://github.com/wolfSSL/wolfssl) - Compact, fast TLS/SSL library targeting embedded and real-time systems with DTLS support.
- [Zephyr Project](https://github.com/zephyrproject-rtos/zephyr) - Linux Foundation RTOS with broad networking support including Bluetooth, Wi-Fi, and Thread.

## Security and Encryption

Libraries, tools, and references for secure communication.

- [Bouncy Castle](https://github.com/bcgit/bc-java) - Comprehensive Java cryptographic library providing TLS, CMS, S/MIME, and protocol implementations.
- [GnuTLS](https://gitlab.com/gnutls/gnutls) - Secure communications library implementing TLS, DTLS, and related protocols with broad algorithm support.
- [libsodium](https://github.com/jedisct1/libsodium) - Portable, easy-to-use crypto library for encryption, signatures, and key exchange in network applications.
- [Matrix Protocol](https://github.com/matrix-org/matrix-spec) - Open standard for secure, decentralised, real-time communication with end-to-end encryption.
- [MbedTLS](https://github.com/Mbed-TLS/mbedtls) - Lightweight, portable TLS implementation ideal for embedded and resource-constrained environments.
- [OpenSSL](https://github.com/openssl/openssl) - Industry-standard toolkit implementing TLS/SSL and a broad cryptographic library.
- [Signal Protocol](https://github.com/signalapp/libsignal) - State-of-the-art end-to-end encryption protocol powering Signal, WhatsApp, and other secure messengers.
- [WireGuard](https://github.com/WireGuard/wireguard-go) - Modern, simple, and fast VPN tunnelling protocol designed as a more secure replacement for IPsec and OpenVPN.

## Books and Courses

### Books

- [An Introduction to Computer Networks](https://intronetworks.cs.luc.edu/) - Comprehensive, freely available undergraduate networking textbook covering TCP/IP, routing, and protocols.
- [Communication Systems](https://www.mheducation.com/highered/product/communication-systems-haykin-moher/M9780471697909.html) - Classic Haykin textbook on analog and digital communication theory widely used in universities.
- [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/index.php) - Leading networking textbook by Kurose and Ross offering free lecture slides and labs.
- [High Performance Browser Networking](https://hpbn.co/) - Free online book by Ilya Grigorik covering HTTP/2, WebRTC, WebSocket, and network performance optimisation.
- [The Architecture of Open Source Applications — nginx](https://aosabook.org/en/v2/nginx.html) - Deep technical walkthrough of nginx's event-driven architecture for high-performance HTTP serving.

### Courses

- [Computer Communications (Coursera)](https://www.coursera.org/learn/packet-switching) - University of Colorado course covering packet switching, TCP/IP, and routing fundamentals.
- [Computer Networking (Georgia Tech / Udacity)](https://www.udacity.com/course/computer-networking--ud436) - Free graduate-level course on routing, congestion control, and software-defined networking.
- [Introduction to IoT (Cisco NetAcad)](https://www.netacad.com/courses/iot-fundamentals) - Free Cisco-curated introduction to IoT protocols, devices, and communication models.
- [Real-Time Communications with WebRTC (Coursera)](https://www.coursera.org/learn/webrtc) - Hands-on course on building peer-to-peer audio and video applications using the WebRTC API.
- [The Bits and Bytes of Computer Networking (Google / Coursera)](https://www.coursera.org/learn/computer-networking) - Google's beginner-friendly networking course covering TCP/IP, DNS, and network troubleshooting.

## Research Papers

Foundational and influential papers in communication systems.

- [A Protocol for Packet Network Intercommunication (Cerf & Kahn, 1974)](https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/cerf74.pdf) - The seminal paper proposing the TCP protocol and the packet-switching internet architecture.
- [End-to-End Arguments in System Design (Saltzer et al., 1984)](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf) - Influential paper arguing that communication functions are best implemented at the endpoints of a network.
- [Ethernet: Distributed Packet Switching for Local Computer Networks (Metcalfe & Boggs, 1976)](https://dl.acm.org/doi/10.1145/360248.360253) - Original ACM paper introducing the Ethernet local area network technology.
- [QUIC: A UDP-Based Multiplexed and Secure Transport (Langley et al., 2017)](https://dl.acm.org/doi/10.1145/3098822.3098842) - Google SIGCOMM paper presenting the design and deployment of the QUIC transport protocol.
- [The Design Philosophy of the DARPA Internet Protocols (Clark, 1988)](https://dl.acm.org/doi/10.1145/52324.52336) - Retrospective paper articulating the original design goals and trade-offs made in the TCP/IP architecture.
- [The Resilient Overlay Networks (Andersen et al., 2001)](https://dl.acm.org/doi/10.1145/502034.502048) - SOSP 2001 paper on application-layer routing overlays for improved reliability over the public internet.
- [WebRTC 1.0: Real-Time Communication Between Browsers (W3C)](https://www.w3.org/TR/webrtc/) - Official W3C specification defining the WebRTC API for browser-based real-time communication.

## Communities

Forums, mailing lists, and active community channels for communication systems professionals.

- [IETF Mailing Lists](https://www.ietf.org/list/) - Official working-group mailing lists for developing and evolving internet standards and protocols.
- [Jitsi Community Forum](https://community.jitsi.org/) - Official Jitsi forum for deployment questions, feature requests, and integration guidance.
- [Matrix Community Room](https://matrix.to/#/#community:matrix.org) - Official Matrix community hub for discussions on the Matrix open communication protocol.
- [MQTT Community Forum](https://community.hivemq.com/) - HiveMQ-hosted forum for MQTT protocol questions, use cases, and broker discussions.
- [Network Engineering Stack Exchange](https://networkengineering.stackexchange.com/) - Q&A community for network engineers covering protocols, architecture, and troubleshooting.
- [r/networking](https://www.reddit.com/r/networking/) - Reddit community for networking and communication systems discussions, news, and career advice.
- [r/WebRTC](https://www.reddit.com/r/WebRTC/) - Reddit community focused on real-time web communication, WebRTC development, and media servers.
- [WebRTC GitHub Discussions](https://github.com/w3c/webrtc-pc/issues) - W3C WebRTC specification issue tracker used for protocol-level discussions and proposals.

## Contribute

Contributions are very welcome! Please read the [Contribution Guidelines](contributing.md) before opening a pull request. Every entry must have a working `https://` link, a clear one-sentence description, and be actively maintained.
