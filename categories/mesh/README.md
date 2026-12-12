[All categories](../../README.md)

# Mesh and local communications

LoRa, Reticulum, Wi-Fi mesh, local messaging, voice and file transfer.

[Amateur LoRa networks](#amateur-lora-networks) · [Local messaging and files](#local-messaging-and-files) · [Local voice and telephony](#local-voice-and-telephony) · [LoRa hardware and tools](#lora-hardware-and-tools) · [LoRaWAN telemetry](#lorawan-telemetry) · [MeshCore](#meshcore) · [Meshtastic](#meshtastic) · [More radio messaging](#more-radio-messaging) · [Reticulum and LXMF](#reticulum-and-lxmf) · [Wi-Fi and IP mesh](#wi-fi-and-ip-mesh)

## Amateur LoRa networks

| Resource | Description | Type |
| --- | --- | --- |
| [LoRa APRS iGate](https://github.com/lora-aprs/LoRa_APRS_iGate) | LoRa APRS gateway and local radio relay software for compatible boards. | Repository |
| [LoRa APRS tracker](https://github.com/lora-aprs/LoRa_APRS_Tracker) | Position beacon and messaging firmware for supported LoRa APRS boards. | Repository |
| [MeshCom 4.0](https://github.com/icssw-org/MeshCom-Firmware) | LoRa packet messaging firmware for the amateur radio MeshCom project. | Repository |

## Local messaging and files

| Resource | Description | Type |
| --- | --- | --- |
| [Briar for Android](https://briarproject.org/download-briar/) | Serverless messaging app able to synchronize directly over Bluetooth and local Wi-Fi during Internet outages. | Release |
| [Ergo IRC server](https://github.com/ergochat/ergo/releases) | IRC server with local accounts and channels. | Release |
| [Gajim](https://gajim.org/download/) | Desktop XMPP client for direct and group chat through a local server such as Prosody. | Collection |
| [LocalSend](https://github.com/localsend/localsend/releases) | Cross-platform transfer of files and text between devices on a local network. | Release |
| [Matrix ecosystem](https://matrix.org/ecosystem/servers/) | Homeserver choices for a LAN chat service. | Collection |
| [Prosody](https://prosody.im/download/) | Lightweight XMPP chat server with Linux packages and source downloads for hosting local accounts and rooms. | Collection |
| [The Lounge](https://github.com/thelounge/thelounge/releases) | Self-hosted browser interface that lets multiple devices use a local IRC server without separate desktop clients. | Release |

## Local voice and telephony

| Resource | Description | Type |
| --- | --- | --- |
| [Asterisk](https://www.asterisk.org/downloads/) | Open-source telephone exchange for local SIP extensions, voicemail and internal calls. | Collection |
| [FreeSWITCH](https://github.com/signalwire/freeswitch) | Programmable IP telephony server and conferencing platform. | Repository |
| [Jitsi Meet](https://github.com/jitsi/jitsi-meet) | Self-hosted group voice and video conferencing over IP. | Repository |
| [Linphone](https://www.linphone.org/en/download/) | SIP softphone clients that can register with a local telephone exchange such as Asterisk. | Collection |
| [Mumble](https://www.mumble.info/downloads/) | Low-latency group voice chat with separate client and server downloads for hosting channels on a local network. | Collection |

## LoRa hardware and tools

| Resource | Description | Type |
| --- | --- | --- |
| [Adafruit nRF52 nrfutil](https://github.com/adafruit/Adafruit_nRF52_nrfutil) | Serial firmware update utility for compatible Adafruit-style nRF52 bootloaders and DFU packages. | Repository |
| [Arduino LoRa](https://github.com/sandeepmistry/arduino-LoRa) | Minimal sender and receiver examples for direct LoRa packets on SX127x hardware, with SPI wiring notes. | Repository |
| [Espressif esptool](https://github.com/espressif/esptool/releases) | Local command-line flashing and chip identification tool for ESP-based boards used in several mesh projects. | Release |
| [Heltec ESP32 library](https://github.com/HelTecAutomation/Heltec_ESP32) | Manufacturer examples for LoRa, LoRaWAN, displays, GPS, sensors and board tests. | Repository |
| [LILYGO LoRa Series](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series) | Manufacturer examples, schematics, board selection instructions and build settings for T-Beam, T3 and related boards. | Repository |
| [RadioLib](https://github.com/jgromes/RadioLib) | Embedded radio library supporting multiple LoRa chip families, raw radio links and LoRaWAN examples. | Repository |
| [Semtech SX1261 and SX1262](https://www.semtech.com/products/wireless-rf/lora-connect/sx1262) | Transceiver datasheet and application notes for radio chips used by many LoRa devices. | Collection |
| [Silicon Labs CP210x drivers](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers) | Virtual serial-port driver downloads for boards with a CP210x USB-to-UART bridge. | Collection |

## LoRaWAN telemetry

| Resource | Description | Type |
| --- | --- | --- |
| [ChirpStack Docker Compose example](https://github.com/chirpstack/chirpstack-docker) | Example configuration for a complete containerized LoRaWAN server environment. | Repository |
| [ChirpStack Gateway Bridge](https://www.chirpstack.io/docs/chirpstack-gateway-bridge/downloads.html) | Linux packages to translate supported gateway traffic into MQTT messages for a local ChirpStack server. | Collection |
| [ChirpStack Gateway OS for Raspberry Pi](https://www.chirpstack.io/docs/chirpstack-gateway-os/install/raspberry-pi.html) | Factory SD-card images and update images. The Full variant includes a LoRaWAN network server for local operation. | Collection |
| [ChirpStack network server](https://www.chirpstack.io/docs/chirpstack/downloads.html) | Linux packages and archives for a private LoRaWAN network server, with SQLite and PostgreSQL variants. | Collection |
| [Eclipse Mosquitto](https://mosquitto.org/download/) | MQTT broker for local sensor and gateway traffic, with source archives, Windows installers and Linux package options. | Collection |
| [LoRa Alliance RP002 1.0.5](https://resources.lora-alliance.org/document/rp002-1-0-5-lorawan-regional-parameters) | Regional parameters including channel plans and data rates for LoRaWAN deployments worldwide. | Reference |
| [LoRa Alliance TS001 1.0.4](https://resources.lora-alliance.org/technical-specifications/ts001-1-0-4-lorawan-l2-1-0-4-specification) | LoRaWAN link-layer specification for battery-powered end devices, frame formats and network exchanges. | Reference |
| [LoRa and LoRaWAN primer](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/) | Explains LoRa modulation and the separate LoRaWAN networking rules, with links to radio and device fundamentals. | Reference |
| [Semtech SX1302 and SX1303 gateway tools](https://github.com/Lora-net/sx1302_hal) | Concentrator driver library, test utilities and packet forwarder for building LoRaWAN gateways. | Repository |
| [Semtech Unified Software Platform](https://github.com/Lora-net/usp) | Device firmware and examples with LoRa Basics Modem for supported Semtech radio families. | Repository |

## MeshCore

| Resource | Description | Type |
| --- | --- | --- |
| [Companion protocol specification](https://github.com/meshcore-dev/MeshCore/blob/main/docs/companion_protocol.md) | Bluetooth LE service identifiers, client commands, response frames and notification formats for building a local client. | Reference |
| [MeshCore firmware by role](https://github.com/meshcore-dev/MeshCore/releases) | Companion firmware connects a client to a radio. Separate Repeater and Room Server images provide relay and group services on supported LoRa boards. | Release |
| [MeshCore firmware source and docs](https://github.com/meshcore-dev/meshcore) | C++ routing library, board definitions, device examples and documentation for the MeshCore protocol. | Repository |
| [MeshCore Python library](https://pypi.org/project/meshcore/) | Async library for local programs that read and send MeshCore messages through a companion radio. | Release |
| [MeshCore quick start](https://files.liamcottle.net/MeshCore/Documentation/MeshCore_Quick_Start_Guide.pdf) | Illustrated guide to companion radios, repeaters, pairing, contacts and first messages. | PDF |
| [meshcore-cli](https://pypi.org/project/meshcore-cli/) | Terminal messaging and administration using a companion radio over serial, Bluetooth LE or TCP, with a serial repeater mode. | Release |
| [MeshOS companion client](https://github.com/andymux/meshos-releases/releases) | Companion app for MeshCore radios. Releases include Android APK and macOS disk image builds. | Release |
| [Repeater and Room Server command reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md) | Console commands for inspecting node state, radio statistics, neighbors, settings and room posts. | Reference |

## Meshtastic

| Resource | Description | Type |
| --- | --- | --- |
| [Community antenna measurements](https://github.com/meshtastic/antenna-reports) | Community reports on antennas tested for Meshtastic devices, including measurement plots and notes. | Repository |
| [Meshtastic Android](https://github.com/meshtastic/Meshtastic-Android/releases) | Phone client for messaging, pairing, configuring nodes, sharing channels and viewing local maps. | Release |
| [Meshtastic Apple clients](https://github.com/meshtastic/Meshtastic-Apple) | Source for the Apple family of clients, including iPhone, iPad and Mac. | Repository |
| [Meshtastic device firmware](https://github.com/meshtastic/firmware/releases) | Versioned firmware bundles for supported radios, with release notes and notices for withdrawn builds. | Release |
| [Meshtastic documentation source](https://github.com/meshtastic/Meshtastic) | Hardware, flashing, device roles, configuration, channels, modules and client manuals in the website repository. | Repository |
| [Meshtastic downloads](https://meshtastic.org/downloads/) | Official client, configuration and firmware distribution options. | Release |
| [Meshtastic firmware source](https://github.com/meshtastic/firmware) | Device firmware source tree, supported boards and build definitions. | Repository |
| [Meshtastic protobuf schemas](https://github.com/meshtastic/protobufs/releases) | Machine-readable message and configuration definitions for custom clients, telemetry decoders and local integrations. | Release |
| [Meshtastic Python CLI and API](https://pypi.org/project/meshtastic/) | Terminal control and scripting for configuring nodes, exchanging messages and reading network information. | Release |
| [Meshtastic Web](https://github.com/meshtastic/web) | Browser client for radios reachable by HTTP, Web Serial or Web Bluetooth. | Repository |
| [meshtasticd installation matrix](https://meshtastic.org/docs/meshtasticd/installation/) | Package and install routes for running a Meshtastic node on a computer with a supported USB or SPI radio. | Reference |

## More radio messaging

| Resource | Description | Type |
| --- | --- | --- |
| [ejabberd](https://www.process-one.net/download/ejabberd/) | XMPP server distributions and messaging platform. | Release |
| [Element Desktop](https://github.com/element-hq/element-desktop/releases) | Desktop Matrix client for private messaging and rooms. | Release |
| [Manyverse](https://github.com/staltz/manyverse) | Peer-synchronized social feeds using Secure Scuttlebutt. | Repository |
| [Nextcloud Talk](https://github.com/nextcloud/spreed) | Chat, calling and conference app for self-hosted Nextcloud. | Repository |
| [Synapse](https://github.com/element-hq/synapse) | Matrix server for chat rooms and messaging with local accounts. | Repository |

## Reticulum and LXMF

| Resource | Description | Type |
| --- | --- | --- |
| [LXMF and lxmd](https://pypi.org/project/lxmf/) | Messaging layer for Reticulum. The included daemon can act as a propagation node that holds messages for later collection. | Release |
| [LXMF Messageboard](https://github.com/chengtripp/lxmf_messageboard) | Community scripts that publish messages sent to a designated LXMF peer on a NomadNet bulletin board. | Repository |
| [Nomad Network (NomadNet)](https://pypi.org/project/nomadnet/) | Terminal client for messaging, browsing and hosting lightweight pages and downloadable files on Reticulum. | Release |
| [Reticulum MeshChat](https://github.com/liamcottle/reticulum-meshchat) | Browser-based interface for Reticulum and LXMF contacts and messages. | Repository |
| [Reticulum Network Stack (RNS)](https://github.com/markqvist/Reticulum/releases) | Python networking stack, transport daemon and tools including rnodeconf. Works across local IP links, RNode LoRa radios and other interfaces. | Release |
| [Reticulum Network Stack manual](https://reticulum.network/manual/Reticulum%20Manual.pdf) | Complete illustrated manual for local and wide-area Reticulum networks, interfaces, tools and application development. | PDF |
| [Reticulum Rust implementation](https://github.com/BeechatNetworkSystemsLtd/Reticulum-rs) | Alternative Reticulum networking implementation in Rust. | Repository |
| [RNode board and installation guide](https://reticulum.network/manual/hardware.html) | Supported development boards, interface choices and firmware installation with the RNS configuration utility. | Reference |
| [RNode firmware](https://github.com/markqvist/RNode_Firmware/releases) | Board-specific firmware that turns compatible hardware into a radio interface for a host running Reticulum. | Release |
| [Sideband](https://github.com/markqvist/Sideband/releases) | Graphical LXMF client for messaging over Reticulum, with Android APKs and desktop packages. | Release |

## Wi-Fi and IP mesh

| Resource | Description | Type |
| --- | --- | --- |
| [AREDN documentation](https://docs.arednmesh.org/en/latest/) | Complete manuals for choosing equipment, installing nodes, linking sites and providing local network services. | Collection |
| [AREDN local software server](https://docs.arednmesh.org/en/latest/arednHow-toGuides/local-software-source.html) | Guide for mirroring AREDN software on a local web server so disconnected nodes can fetch packages. | Reference |
| [AREDN releases](https://downloads.arednmesh.org/releases/) | Amateur Radio Emergency Data Network firmware and packages for supported wireless networking hardware. | Collection |
| [B.A.T.M.A.N. advanced releases](https://downloads.open-mesh.org/batman/releases/) | Versioned Linux batman-adv mesh networking sources and utilities for bridging Ethernet frames across nodes. | Collection |
| [Babel routing daemon](https://github.com/jech/babeld) | IP routing daemon for multi-hop wired and wireless networks, including mixed IPv4 and IPv6 environments. | Repository |
| [cjdns](https://github.com/cjdelisle/cjdns) | Encrypted peer-routed IPv6 overlay with local peering. | Repository |
| [hostapd](https://w1.fi/hostapd/) | Access point and authentication daemon for hosting a local Wi-Fi network on compatible Linux or FreeBSD hardware. | Collection |
| [LibreMesh packages](https://github.com/libremesh/lime-packages) | OpenWrt packages and configuration modules for community Wi-Fi mesh networks. | Repository |
| [mesh11sd](https://github.com/openNDS/mesh11sd) | OpenWrt management daemon and setup guides for IEEE 802.11s Wi-Fi mesh backhaul. | Repository |
| [Yggdrasil](https://github.com/yggdrasil-network/yggdrasil-go) | Encrypted IPv6 overlay across direct IP peers and connected LANs. | Repository |

[All categories](../../README.md)
