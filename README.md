# Awesome Communication Systems [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources for wireless and cellular communication systems — covering 5G, 4G/LTE, 3G/UMTS, 2G/GSM, satellite communications, software-defined radio, simulators, books, research papers, and communities.

## Contents

- [5G and Beyond](#5g-and-beyond)
- [4G and LTE](#4g-and-lte)
- [3G and UMTS](#3g-and-umts)
- [2G and GSM](#2g-and-gsm)
- [Satellite Communications](#satellite-communications)
- [IoT and Embedded Communication](#iot-and-embedded-communication)
- [Software-Defined Radio](#software-defined-radio)
- [Simulators and Testbeds](#simulators-and-testbeds)
- [Spectrum and Signal Analysis](#spectrum-and-signal-analysis)
- [Books and Courses](#books-and-courses)
  - [Books](#books)
  - [Courses](#courses)
- [Research Papers](#research-papers)
- [Communities](#communities)
- [Contribute](#contribute)

## 5G and Beyond

Standards, open-source implementations, and tools for 5G New Radio (NR) and beyond.

- [3GPP Release 15 (5G NR)](https://www.3gpp.org/release-15) - The foundational 3GPP release defining the first complete 5G New Radio specification.
- [3GPP Release 18 (5G-Advanced)](https://www.3gpp.org/release-18) - 3GPP's 5G-Advanced release introducing enhanced MIMO, sidelink, and AI/ML integration.
- [5G-MAG Reference Tools](https://github.com/5G-MAG/rt-5gms-application-server) - Open-source 5G Media Access Gateway reference implementation for streaming over 5G.
- [free5GC](https://github.com/free5gc/free5gc) - Open-source 5G core network implementation based on 3GPP Release 15.
- [ORAN Alliance Specifications](https://www.o-ran.org/specifications) - Open RAN interface specifications enabling disaggregated, interoperable 5G radio access networks.
- [Open5GS](https://github.com/open5gs/open5gs) - Open-source 5G core and EPC implementation supporting NSA and SA deployment modes.
- [OpenAirInterface 5G NR](https://gitlab.eurecom.fr/oai/openairinterface5g) - Open-source 5G NR gNB and UE software stack from EURECOM.
- [srsRAN Project](https://github.com/srsran/srsRAN_Project) - Open-source, standards-compliant 5G RAN software stack from Software Radio Systems.

## 4G and LTE

Specifications, implementations, and tools for 4G Long-Term Evolution (LTE) networks.

- [3GPP Release 8 (LTE)](https://www.3gpp.org/release-8) - The original 3GPP release launching the LTE standard for 4G mobile broadband.
- [EUTRAN Architecture Overview](https://www.sharetechnote.com/html/Handbook_LTE.html) - Comprehensive LTE/4G reference handbook covering RRC, PDCP, RLC, MAC, and PHY layers.
- [LTE Cell Scanner](https://github.com/JiaoXianjun/LTE-Cell-Scanner) - Open-source SDR-based LTE cell scanner and signal decoder.
- [Open Air Interface LTE](https://openairinterface.org/oai-lte-enodeb/) - EURECOM's open-source software implementation of the LTE protocol stack for eNB and UE.
- [Open LTE](https://github.com/mgp25/OpenLTE) - Open-source LTE library implementing portions of the 3GPP LTE specification.
- [srsRAN 4G](https://github.com/srsran/srsRAN_4G) - Complete open-source 4G LTE software radio suite including eNB, UE, and EPC components.

## 3G and UMTS

Resources for 3G Universal Mobile Telecommunications System (UMTS) and WCDMA.

- [3GPP Release 99 (UMTS)](https://www.3gpp.org/release-1999) - The initial 3GPP release defining the UMTS standard and WCDMA radio interface.
- [ETSI UMTS Specifications](https://www.etsi.org/technologies/mobile/3g) - ETSI's official 3G/UMTS technology page linking to standards, white papers, and industry resources.
- [HSDPA Explained](https://www.sharetechnote.com/html/WCDMA_HSDPA.html) - Detailed technical reference for HSDPA (High-Speed Downlink Packet Access) in UMTS networks.
- [Osmocom UMTS](https://osmocom.org/projects/umts) - Open-source implementation of UMTS network elements maintained by the Osmocom community.
- [WCDMA for UMTS (Holma & Toskala)](https://www.wiley.com/en-us/WCDMA+for+UMTS%3A+HSPA+Evolution+and+LTE%2C+5th+Edition-p-9780470686461) - Definitive textbook on WCDMA radio technology and HSPA evolution by Holma and Toskala.

## 2G and GSM

Standards, open-source implementations, and learning resources for 2G GSM networks.

- [3GPP GSM Specifications](https://www.3gpp.org/specifications-groups/ran/topics/gsm) - Official 3GPP GSM specification series covering the complete 2G radio and core network standards.
- [Airprobe](https://github.com/gsmphon/airprobe) - Open-source GSM protocol analyzer and air interface monitor for 2G networks.
- [GNU Radio GSM](https://github.com/ptrkrysik/gr-gsm) - GNU Radio based GSM receiver for decoding and analysing GSM downlink transmissions.
- [Osmocom GSM](https://osmocom.org/projects/cellular-infrastructure/wiki) - Open-source GSM/GPRS/EDGE network stack including BTS, BSC, and core network elements.
- [OsmocomBB](https://osmocom.org/projects/baseband/wiki) - Open-source GSM baseband firmware running on real mobile phone hardware for research.

## Satellite Communications

Tools, standards, and resources for SATCOM — LEO, MEO, GEO, and direct-to-device systems.

- [Celestia](https://github.com/CelestiaProject/Celestia) - Real-time 3D space simulation software useful for visualising satellite orbits and coverage areas.
- [GNU Radio Satellite](https://github.com/daniestevez/gr-satellites) - GNU Radio decoder for a large collection of amateur and scientific satellites.
- [GPredict](https://github.com/csete/gpredict) - Real-time satellite tracking and orbit prediction application with Doppler correction support.
- [Iridium Toolkit](https://github.com/muccc/iridium-toolkit) - Open-source toolkit for receiving and decoding Iridium LEO satellite signals.
- [Libre Space Foundation](https://libre.space/) - Non-profit developing open-source satellite ground station software, spacecraft, and mission tools.
- [Orbitron](https://www.stoff.pl/) - Satellite tracking system for Windows with real-time orbital prediction and antenna rotator control.
- [Predict](https://github.com/kd2bd/predict) - Open-source satellite tracking and orbital prediction program used widely by amateur radio operators.
- [SatNOGS](https://satnogs.org/) - Open-source global network of satellite ground stations for telemetry collection and observation scheduling.
- [Skyfield](https://github.com/skyfielders/python-skyfield) - Python library for computing satellite positions, passes, and ground track from TLE data.
- [Space-Track.org](https://www.space-track.org/) - Authoritative source for Two-Line Element (TLE) orbital data, operated by US Space Command.
- [Stellarium](https://github.com/Stellarium/stellarium) - Open-source planetarium with satellite module for real-time pass prediction and sky visualisation.

## IoT and Embedded Communication

Protocols, stacks, and toolkits for resource-constrained IoT devices and embedded wireless systems.

- [Arduino MQTT (PubSubClient)](https://github.com/knolleary/pubsubclient) - Lightweight MQTT client library for Arduino, widely used in IoT sensor and actuator projects.
- [Contiki-NG](https://github.com/contiki-ng/contiki-ng) - Open-source OS for the IoT featuring IEEE 802.15.4, 6LoWPAN, CoAP, and MQTT stacks.
- [Eclipse Californium](https://github.com/eclipse-californium/californium) - Leading open-source Java CoAP framework for constrained IoT devices and gateways.
- [ESP-IDF](https://github.com/espressif/esp-idf) - Espressif's official IoT development framework with built-in Wi-Fi, Bluetooth, MQTT, and HTTP/S stacks.
- [LoRaWAN Specification](https://resources.lora-alliance.org/home) - LoRa Alliance's open specification for low-power wide-area IoT communication.
- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) - Portable C-language TLS and cryptographic library targeting embedded and IoT systems.
- [RIOT OS](https://github.com/RIOT-OS/RIOT) - Real-time operating system for IoT devices supporting 6LoWPAN, CoAP, MQTT-SN, and LoRaWAN.
- [wolfSSL](https://github.com/wolfSSL/wolfssl) - Compact, fast TLS/SSL library targeting embedded and real-time systems with DTLS support.
- [Zephyr Project](https://github.com/zephyrproject-rtos/zephyr) - Linux Foundation RTOS with broad networking support including Bluetooth, Wi-Fi, and Thread.

## Software-Defined Radio

SDR hardware platforms, frameworks, and tools for wireless signal capture and experimentation.

- [CubicSDR](https://github.com/cjcliffe/CubicSDR) - Cross-platform SDR application with real-time spectrum visualisation and demodulation.
- [GNU Radio](https://github.com/gnuradio/gnuradio) - Leading open-source software development toolkit for signal processing and SDR application development.
- [GQRX](https://github.com/gqrx-sdr/gqrx) - Open-source SDR receiver powered by GNU Radio with a graphical spectrum analyser and waterfall display.
- [HackRF One](https://github.com/greatscottgadgets/hackrf) - Open-source SDR transceiver platform covering 1 MHz to 6 GHz, popular for research and education.
- [Lime Suite](https://github.com/myriadrf/LimeSuite) - Open-source driver and support software for the LimeSDR family of wideband SDR transceivers.
- [LuaRadio](https://github.com/vsergeev/luaradio) - Lightweight SDR framework written in Lua for signal processing flow graphs.
- [OpenWebRX](https://github.com/jketterl/openwebrx) - Web-based multi-user SDR receiver with real-time spectrum and demodulation, accessible via browser.
- [RTLSDR Blog](https://www.rtl-sdr.com/) - Community resource and news hub for RTL-SDR, covering tutorials, hardware reviews, and experiments.
- [rtl-sdr](https://github.com/osmocom/rtl-sdr) - Driver turning low-cost DVB-T USB sticks into wideband SDR receivers for signal analysis.
- [SDR++](https://github.com/AlexandreRouma/SDRPlusPlus) - Cross-platform, high-performance SDR application with plugin architecture and multi-device support.
- [SoapySDR](https://github.com/pothosware/SoapySDR) - Vendor-neutral SDR hardware abstraction layer enabling uniform API access across dozens of SDR devices.
- [URH (Universal Radio Hacker)](https://github.com/jopohl/urh) - Wireless protocol investigation tool for capturing, analysing, and decoding unknown radio signals.

## Simulators and Testbeds

Network simulators, emulators, and testbeds for wireless and cellular system evaluation.

- [Colosseum](https://www.colosseum.net/) - The world's largest wireless network emulator, hosted at Northeastern University, using SDR and channel emulation at scale.
- [MATLAB 5G Toolbox](https://www.mathworks.com/products/5g.html) - MATLAB toolbox providing simulation models and reference designs for 5G NR waveforms and link-level evaluation.
- [MATLAB LTE Toolbox](https://www.mathworks.com/products/lte.html) - MATLAB toolbox for modelling, simulating, and testing LTE and LTE-Advanced systems.
- [ns-3 LTE/5G Module](https://www.nsnam.org/) - The ns-3 network simulator with LTE and 5G NR modules for protocol-level simulation research.
- [OMNET++ INET](https://inet.omnetpp.org/) - Open-source OMNET++ simulation framework with wireless, LTE, and IEEE 802.11 protocol models.
- [OpenAirInterface Testbed](https://openairinterface.org/) - Community-driven open-source real-time wireless testbed for 4G and 5G experimentation.
- [POWDER Platform](https://powderwireless.net/) - NSF-funded outdoor wireless testbed in Salt Lake City offering programmable 5G and LTE infrastructure.
- [SHARC-NET](https://www.sharcnet.ca/) - Canadian high-performance computing consortium providing resources for large-scale wireless simulation.
- [WARP Project](https://warpproject.org/) - Rice University's wireless open-access research platform for real-time 802.11 and LTE prototyping.

## Spectrum and Signal Analysis

Tools and references for RF spectrum monitoring, measurement, and signal intelligence.

- [baudline](https://www.baudline.com/) - High-performance signal analysis tool for real-time spectrum and time-frequency visualisation.
- [JAERO](https://github.com/jontio/JAERO) - Open-source SATCOM ACARS decoder for receiving aviation satellite messages via SDR.
- [Kismet](https://github.com/kismetwireless/kismet) - Wireless network detector, sniffer, and intrusion detection framework for Wi-Fi, Bluetooth, and cellular.
- [Multimon-ng](https://github.com/EliasOenal/multimon-ng) - Digital radio decoder supporting POCSAG, AFSK, FSK, and other common signalling formats.
- [REDHAWK](https://github.com/RedhawkSDR/redhawk) - US DARPA-derived open-source SDR framework for developing, deploying, and managing complex waveform applications.
- [Spectrum Painter](https://github.com/polygon/spectrum_painter) - Tool for transmitting images in the RF spectrum as a waterfall display using SDR hardware.
- [Wireshark](https://github.com/wireshark/wireshark) - World's most popular network protocol analyser, supporting LTE MAC, NAS, RLC and other cellular dissectors.

## Books and Courses

### Books

- [4G: LTE/LTE-Advanced for Mobile Broadband (Dahlman et al.)](https://www.elsevier.com/books/4g-lte-lte-advanced-for-mobile-broadband/dahlman/978-0-12-812475-9) - Authoritative textbook on LTE and LTE-Advanced radio technology by Ericsson engineers.
- [5G NR: The Next Generation Wireless Access Technology (Dahlman et al.)](https://www.elsevier.com/books/5g-nr-the-next-generation-wireless-access-technology/dahlman/978-0-12-822320-3) - Comprehensive 5G NR reference by Ericsson engineers covering physical layer, protocols, and architecture.
- [Introduction to Wireless and Mobile Systems (Agrawal)](https://www.cengage.com/c/introduction-to-wireless-and-mobile-systems-4e-agrawal/9781305087330/) - Undergraduate-level textbook covering cellular architecture, mobility management, and wireless protocols.
- [Satellite Communications Systems (Pratt et al.)](https://www.wiley.com/en-us/Satellite+Communications+Systems%3A+Systems%2C+Techniques+and+Technology%2C+5th+Edition-p-9780470710265) - Comprehensive textbook on satellite orbit mechanics, link budgets, and communication system design.
- [Wireless Communications (Goldsmith)](https://web.stanford.edu/~dntse/wireless_book.html) - Stanford textbook on wireless channel modelling, modulation, and capacity, with free online access.
- [Wireless Communications: Principles and Practice (Rappaport)](https://www.pearson.com/en-us/subject-catalog/p/wireless-communications-principles-and-practice/P200000003281) - Classic industry-standard reference on propagation, modulation, and cellular system design.

### Courses

- [5G for Everyone (Qualcomm / Coursera)](https://www.coursera.org/learn/5g-for-everyone) - Qualcomm's introductory Coursera course covering 5G use cases, architecture, and spectrum fundamentals.
- [Digital Communications (MIT OpenCourseWare)](https://ocw.mit.edu/courses/6-450-principles-of-digital-communications-i-fall-2006/) - MIT graduate course on information theory, modulation, and channel coding for digital communications.
- [LTE and Beyond (IEEE Learning)](https://ieeexplore.ieee.org/courses/lte-and-beyond) - IEEE course on LTE evolution, LTE-Advanced features, and the path towards 5G.
- [Software Defined Radio with HackRF (Michael Ossmann)](https://greatscottgadgets.com/sdr/) - Free hands-on SDR course using HackRF hardware, covering DSP fundamentals and wireless protocols.
- [Wireless Communications (NPTEL)](https://nptel.ac.in/courses/117105080) - IIT Bombay NPTEL course on wireless channel characterisation, OFDM, MIMO, and 4G/5G fundamentals.

## Research Papers

Foundational and influential papers in wireless and cellular communication systems.

- [A History of the Evolution from 1G to 4G (Shukla et al., 2013)](https://ieeexplore.ieee.org/document/6672548) - IEEE survey tracing the generational evolution of mobile communication technologies.
- [Channel Estimation Techniques in LTE (Lim et al., 2010)](https://ieeexplore.ieee.org/document/5401153) - IEEE paper evaluating pilot-based channel estimation methods for LTE downlink receivers.
- [Coordinated Multipoint Transmission and Reception in LTE-Advanced (Lee et al., 2012)](https://ieeexplore.ieee.org/document/6211349) - IEEE paper on CoMP technology improving cell-edge throughput in LTE-Advanced deployments.
- [Massive MIMO for Next Generation Wireless Systems (Larsson et al., 2014)](https://ieeexplore.ieee.org/document/6736761) - Influential IEEE Communications Magazine paper on the capacity and energy efficiency of massive MIMO.
- [Millimeter Wave Mobile Communications for 5G Cellular (Rappaport et al., 2013)](https://ieeexplore.ieee.org/document/6515173) - Seminal IEEE Access paper establishing the propagation case for mmWave frequencies in 5G.
- [Network Slicing for 5G with SDN/NFV (Zhang et al., 2017)](https://ieeexplore.ieee.org/document/7926920) - IEEE Network paper on realising 5G network slicing using software-defined networking and NFV.
- [Non-Orthogonal Multiple Access for 5G (Dai et al., 2015)](https://ieeexplore.ieee.org/document/7273963) - IEEE VTM paper introducing NOMA as a key multiple access scheme for 5G systems.
- [Open-Source Cellular Network: OpenBTS (Rosen & Reed, 2011)](https://dl.acm.org/doi/10.1145/2184468.2184477) - ACM paper describing OpenBTS, the first open-source GSM base station implementation.
- [Physical Layer Security in Wireless Communications (Wu et al., 2018)](https://ieeexplore.ieee.org/document/8187178) - IEEE survey on exploiting the wireless physical layer for confidentiality and authentication.
- [The 5G Ecosystem (GSMA Intelligence, 2019)](https://data.gsmaintelligence.com/research/research/research-2019/the-5g-era) - GSMA report analysing the global 5G ecosystem, readiness, and economic impact.

## Communities

Forums, mailing lists, and communities for wireless and cellular communications engineers.

- [3GPP Portal](https://portal.3gpp.org/) - Official 3GPP document portal for accessing all standards, meeting documents, and working group outputs.
- [Cellular News](https://www.cellular-news.com/) - Industry news aggregator covering cellular network deployments, 5G rollouts, and telecom business.
- [DSP Stack Exchange](https://dsp.stackexchange.com/) - Q&A community covering digital signal processing, modulation, and baseband algorithm design.
- [HackerNews Wireless Tag](https://news.ycombinator.com/news) - Tech community discussions occasionally featuring cellular, SDR, and wireless research news.
- [Osmocom Mailing Lists](https://lists.osmocom.org/mailman/listinfo) - Active mailing lists for open-source cellular infrastructure projects including OsmocomBB and Open5GS.
- [r/5G](https://www.reddit.com/r/5G/) - Reddit community for 5G news, deployment updates, and technical discussions.
- [r/RTLSDR](https://www.reddit.com/r/RTLSDR/) - Reddit community for RTL-SDR experimenting, satellite tracking, and cellular signal decoding.
- [Telecom Infra Project (TIP)](https://telecominfraproject.com/) - Facebook-founded industry consortium developing open, disaggregated telecom infrastructure for 4G and 5G.
- [Wireless Innovation Forum](https://www.wirelessinnovation.org/) - Industry body advancing SDR, cognitive radio, and spectrum-sharing technology through working groups.

## Contribute

Contributions are very welcome! Please read the [Contribution Guidelines](contributing.md) before opening a pull request. Every entry must have a working `https://` link, a clear one-sentence description, and relate directly to wireless or cellular communication systems.
