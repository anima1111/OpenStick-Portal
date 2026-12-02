# OpenStick Portal - Debian 13 Gateway Manager and HTTPS WebUI
Web Dashboard and Bash script for managing your OpenStick networking configurations easily. Currently manages the following 3 modes of connections:

- USB → Wi-Fi → Tor → Internet
- USB → 4G LTE → Tor → Internet
- Wi-Fi hotspot → 4G LTE → Tor → Internet

Script can also takes care software prerequisites for setting up Tor and Pihole DNS services within the OpenStick.

MAIN COMMAND
------------
Install this script as /usr/local/sbin/portal (the installer does this):

  `sudo bash ./portal install`

The install command is now unified: it installs/configures Tor, Pi-hole,
iptables-nft/nftables support, ZRAM configuration when available, and the
HTTPS Portal web application. It detects existing Tor/Pi-hole installations
and reuses them. Pi-hole's installer may still ask interactive setup questions.
Do not enable Pi-hole DHCP; NetworkManager already provides DHCP on the USB/AP
networks. The Portal configures Pi-hole FTL on 5335 and Tor DNSPort on 5353.

IMPORTANT DEVICE LIMITATION
---------------------------
The UZ801 was used as the main target device for the OpenStick Portal script, but
other OpenStick devices may be compatible. Installation may be slow or memory
constrained due to the 512MB RAM of the UZ801, so mileage may vary depending on
other device's CPU & RAM specs.

WEB UI
------
- USB Ethernet: https://192.168.5.1:8443/
- Wi-Fi: use the current wlan0 IPv4 address, port 8443.
  - Username: admin
  - Password: generated during install and printed once.
  - To regenerate:
    - `sudo portal webui-password`

The certificate is self-signed, so the browser will warn until you trust it.
The firewall permits the Portal HTTPS port only when packets enter usb0 or
wlan0. This is an interface restriction, not a replacement for authentication.

GATEWAY MODES
-------------
USB clients -> Wi-Fi uplink -> Tor:	`sudo portal mode usb-wifi`

USB clients -> LTE uplink -> Tor:	`sudo portal mode usb-lte`

Wi-Fi AP clients -> LTE -> Tor:		`sudo portal mode wifi-lte`

Stop gateway services; keep forwarding blocked:	`sudo portal mode off`


USB MANAGEMENT RECOVERY (IMPORTANT)
-----------------------------------
The Portal now treats the original NetworkManager profile 'usb' and interface
usb0 as the permanent management connection. It enables autoconnect for that
profile and does not change its existing IPv4/shared/DHCP settings. The expected
OpenStick address remains 192.168.5.1/24.

On every reboot, the gateway automatically returns to OFF (fail-closed),
turns off Wi-Fi/LTE uplink and hotspot profiles, and restores USB management
when usb0 appears. A USB disconnect reported by NetworkManager also resets the
gateway to OFF; reconnecting the cable triggers USB recovery. During shutdown
or poweroff, the selected gateway mode is saved as OFF and Tor/Pi-hole are
stopped. This prevents a prior gateway mode from interfering with the next
USB management session. After reconnecting over USB, explicitly select a mode
again if Internet sharing is wanted:

  `ssh <user>@192.168.5.1`
  
  `sudo portal mode usb-wifi`
  

To apply this recovery feature to an existing Portal installation without
reinstalling Pi-hole or Tor, copy the updated script to the device and run:

  `sudo install -m 0755 ./portal /usr/local/sbin/portal`
  
  `sudo portal usb-recovery-install`


That command installs/enables the USB recovery services and immediately
returns the gateway to OFF while bringing up USB management. If the USB
interface is already present but recovery did not run, execute:

  `sudo portal boot-recover`
  
  `sudo portal status`


The Portal does not replace NetworkManager or alter the USB profile's existing
IPv4 addressing method. It only pins the profile to usb0 and enables
connection.autoconnect so the management link can return automatically.

NETWORK CONFIGURATION
---------------------
Wi-Fi can be scanned from the web UI or entered manually. Save SSID, choose
WPA/WPA2 Personal or Open, and enter a password. A blank WPA password preserves
the existing saved password. Settings are saved to the NetworkManager profile
and are used the next time Mode 1 is activated. The web UI also lets you edit
the Wi-Fi hotspot SSID and WPA/WPA2 password used by Mode 3. The scan button
may not return results while wlan0 is actively operating as an access point;
manual SSID entry is always available.

LTE fields include APN, username, password, SIM PIN, and dial number. Blank
optional credentials preserve the currently saved values. The default APN
profile name remains 'lte'. Saving does not connect the modem; activate an LTE
mode after inserting a SIM and confirming carrier service.

COMMANDS
--------
  `sudo portal install`           Full gateway + web UI install/repair
  
  `sudo portal webui-install`     Alias for the full install/repair
  
  `sudo portal status`            Status and diagnostics
  
  `sudo portal test`              Tor SOCKS + Pi-hole DNS test
  
  `sudo portal wifi-config SSID wpa-psk PASSWORD`
  
  `sudo portal wifi-config SSID open -`
  
  `sudo portal lte-config APN [USERNAME|-] [PASSWORD|-] [SIM_PIN|-] [DIAL|-]`
  
  `sudo portal hotspot-config SSID PASSWORD`
  
  `sudo portal restore-autoconnect`
  
  `sudo portal webui-password`

  `sudo portal poweroff`
  
  `sudo portal uninstall`         Interactive full uninstall


UNINSTALL
---------
The web UI includes an Uninstall Everything action; it requires typing
REMOVE PORTAL. The CLI command `sudo portal uninstall` requires the same typed
confirmation. It removes Portal, its HTTPS service, Pi-hole via Pi-hole's own
uninstaller, Tor, Portal-owned nftables/iptables rules, and Portal firewall
systemd integration. It restores saved NetworkManager autoconnect values and
pre-install copies of modified Tor/ZRAM/NetworkManager files where available.

It deliberately preserves NetworkManager, modem drivers, and existing
NetworkManager profiles (including usb, Wi-Fi, hotspot, and lte). It removes
ZRAM tools if Portal appears to have installed them; if a pre-install ZRAM
configuration backup exists, it restores that configuration and keeps the
existing ZRAM package. It retains shared Debian dependencies rather than
running apt autoremove. Pi-hole is uninstalled using its official uninstaller;
shared dependencies are kept.

MIGRATION FROM THE PREVIOUS RELEASE
-----------------------------------
The new installer uses the command `portal` and migrates mode/autoconnect state
and backups from /etc/uz801-gateway and /var/backups/uz801-gateway. It disables
and removes the old uz801-gateway systemd services and firewall drop-in. The
old command is no longer needed.

SECURITY NOTES
--------------
The web server binds to all interfaces, but the nftables input chain permits
TCP 8443 only on usb0 and wlan0. The server requires HTTP Basic authentication
inside TLS and uses a strict allowlist of actions; it does not expose arbitrary
shell execution. Use a strong generated password and do not expose port 8443
through port forwarding. A local self-signed TLS certificate is generated.

TEST STATUS
-----------
This package is syntax-checked locally (Bash parser and embedded Python).
It has not been executed on the UZ801 hardware. Run install while connected
through USB Ethernet, then check:

  `sudo systemctl status portal-webui.service`
  
  `sudo portal status`
  
  `sudo portal test`

