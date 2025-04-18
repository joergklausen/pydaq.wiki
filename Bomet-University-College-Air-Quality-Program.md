Jörg Klausen, MeteoSwiss - joerg.klausen@meteoswiss.ch

2025-04-18

## Introduction and Acknowledgments
After installations of iQAir Visual Outdoor sensors at Huduma Center in Bomet, and the Mogogosiek Tea Factory in 2023, the Swiss Academy of Sciences Commission of Atmospheric Chemistry and Physics (SCNAT ACP) accepted a project proposal by Dr. Recha Wambongo from the Bomet University College to install and operate a Thermo 49i ozone analyzer. The Commission was partially successful in acquiring the necessary funds for peripherals and a data acquisition system. The Office for Waste, Water, Energy and Air (AWEL) of the Canton of Zurich's Air Quality Laboratory provided the actual instrument, and the WMO Global Atmosphere Watch World Calibration Center for O3, CO, CH4 and N2O (GAW WCC-CH) at the Swiss Federal Laboratories for Materials Science and Technology Empa kindly verified its calibration. The setup and data acquisition system was designed by MeteoSwiss.

## Setup
The 49i instrument and a Raspberry Pi 5 (RPI) are connected via LAN cable to an LTE modem-router. The instrumentation is protected from power surges or short power interruptions with a small UPS. Air is sucked by the internal pump of the 49i analyzer through a simple upside-down plastic funnel on the far end of a teflon tube that is connected to the inlet port of the instrument. The RPI is setup 'headless', aka without keyboard, mouse or display. It is configured to be accessible via https://connect.raspberrypi.com/devices. There are two possible variants to connect the system to the internet.

### Setup A: Raspberry Pi connected to the internet via wlan0
In this setup, the internet access is provided through the internal WIFI of the RPI wlan0. The TCP/IP port eth0 is configured with a static IP address. The 49i instrument is also configured with a static IP address. In this setup, the LTE modem-router only serves as a router, providing additional LAN ports for future expansion of the system. The benefit of this setup is that the LAN is not directly connected to the internet. The drawback of this setup is the need for a stable WIFI signal in the vicinity of the RPI.

### Setup B: Internet access through the LTE modem-router
In this setup, the LTE modem-router needs to be equipped with a SIM card providing internet connectivity via GSM. The RPI needs to be reconfigured to be in the same network as provided by the router. Ideally, the router is configured to reserve a range of IP addresses for the instruments, which should always be configured with fixed IP addresses. This allows the data acquisition system to address each instrument unambiguously. The benefit of this solution is a potentially more stable internet access. The drawback is additional cost for the SIM card and data bundles or data plan.

