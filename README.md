# RTL-SDR V4 with Raspberry Pi for FlightRadar24 (fr24feed)

How to get an RTL-SDR V4 working for FlightRadar24 on a Raspberry Pi 3b+.

## Problem statement

I wanted to make a RTL-SDR V4 work on a Raspberry Pi 3B+ to collect data for FlightRadar24 using fr24feed. For this you have two options:

- Use FlightRadar's own image (no idea if that one works), or;
- Do It Yourself on Raspberry Pi OS.

I wanted to opt for the second option, since I don't prefer to use a random image where I can't find any source code on how it was built. The instructions on the flightradar website are simple, just execute:

```wget -qO- https://fr24.com/install.sh | sudo bash -s```

However, at the time of writing __this doesn't work for RTL-SDR V4__.

This script installs `fr24feed` with a dependency called `dump1090-mutability`. It seems like it tries to run an older `armhf` binary which is perhaps compiled against an old `librtlsdr` library, while the Raspberry Pi is `arm64`, although I'm not sure if this is the problem. For sure I got a lot of funky errors like:

```bash
[E] write_locked - missing monitor file pointer
```

and:

```text
[...]
2020-07-16 13:13:48 | [reader][i]Connected to the receiver, configuring
2020-07-16 13:13:48 | [reader][i]Configured, processing messages
2020-07-16 13:13:49 | [reader][i]Connection terminated
2020-07-16 13:13:49 | [main][i]Terminating child process 6205 with SIGTERM
2020-07-16 13:13:54 | [reader][i]Connecting to DVBT receiver via (exe:///usr/bin/dump1090-mutability --net-http-port 8080 --raw)
2020-07-16 13:13:55 | [reader][i]Connected to the receiver, configuring
2020-07-16 13:13:55 | [reader][i]Configured, processing messages
2020-07-16 13:13:55 | [reader][i]Connection terminated
2020-07-16 13:13:55 | [main][i]Terminating child process 6216 with SIGTERM
2020-07-16 13:14:00 | [feed][n]ping 9
[...]
```

## Making it work

Eventually we somehow have to run the `https://fr24.com/install.sh` because it creates some directories and symlinks that we need to run the `fr24feed` service properly. The trick is to first manually build and install the `1090dump-mutability` binary before the `install.sh` script gets a chance to do this.

### Step 1: install Raspbian OS

I used the [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Since I want a standalone device, I choose the `Raspberry Pi OS Lite` option for a minimal configuration without GUI and other bloatware. Make sure you configure WiFi, SSH login and set a locale.

### Step 2: boot into the device and install additional tools

To get started we need some extra tooling:

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install locales-all vim
sudo reboot # get everything to the latest version

sudo apt install libusb-1.0-0-dev git cmake build-essential pkg-config debhelper
```

### Step 3: get librtlsdr for RTL-SDR V4

These steps are based on the [RTL-SDR Blog V4 Users Guide](https://www.rtl-sdr.com/v4/). Install the latest libraries:

```bash
sudo apt update
sudo apt install libusb-1.0-0-dev git cmake build-essential pkg-config
sudo apt install debhelper

git clone https://github.com/osmocom/rtl-sdr
cd rtl-sdr
sudo dpkg-buildpackage -b --no-sign
cd ..

sudo dpkg -i librtlsdr0_*.deb
sudo dpkg -i librtlsdr-dev_*.deb
sudo dpkg -i rtl-sdr_*.deb
```

### Step 4: manually compile and build dump1090-mutability

Next we need to build `dump1090-mutability`, the package that actually collects data via the RTL-SDR V4.

First clone the repo:

```bash
git clone https://github.com/adsb-related-code/dump1090-mutability
```

Next we need to edit the `Makefile`. The current one is based on some old `GCC` version (<10) and will give you errors like:

```text
/usr/bin/ld: interactive.o:././dump1090.h:381: multiple definition of `Modes'; dump1090.o:././dump1090.h:381: first defined here
/usr/bin/ld: mode_ac.o:././dump1090.h:381: multiple definition of `Modes'; dump1090.o:././dump1090.h:381: first defined here
[...]
/usr/bin/ld: convert.o:././dump1090.h:381: multiple definition of `Modes'; dump1090.o:././dump1090.h:381: first defined here
collect2: error: ld returned 1 exit status
make[2]: *** [Makefile:54: dump1090] Error 1
make[2]: Leaving directory '/home/x/dump1090-mutability'
```

You will also get another error:

```text
interactive.c: In function ‘interactiveShowData’:
interactive.c:143:44: error: ‘%03d’ directive output may be truncated writing between 3 and 9 bytes into a region of size 5 [-Werror=format-truncation=]
  143 |                         snprintf(strFl,6,"F%03d",((a->altitude+50)/100));
      |                                            ^~~~
interactive.c:143:42: note: directive argument in the range [-21474835, 21474836]
  143 |                         snprintf(strFl,6,"F%03d",((a->altitude+50)/100));
      |                                          ^~~~~~~
In file included from /usr/include/stdio.h:970,
                 from dump1090.h:65,
                 from interactive.c:50:
In function ‘snprintf’,
    inlined from ‘interactiveShowData’ at interactive.c:143:25:
/usr/include/aarch64-linux-gnu/bits/stdio2.h:68:10: note: ‘__builtin___snprintf_chk’ output between 5 and 11 bytes into a destination of size 6
   68 |   return __builtin___snprintf_chk (__s, __n, __USE_FORTIFY_LEVEL - 1,
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
   69 |                                    __glibc_objsize (__s), __fmt,
      |                                    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
   70 |                                    __va_arg_pack ());
      |                                    ~~~~~~~~~~~~~~~~~
```

#### The fix

To fix this, we need to make it compatible with newer GCC version.

Open the Makefile with vim and change the `CFLAGS` option:

```bash
diff --git a/Makefile b/Makefile
index 584bb9b..1b82bdb 100644
--- a/Makefile
+++ b/Makefile
@@ -15,7 +15,7 @@ EXTRACFLAGS=-DHTMLPATH=\"$(SHAREDIR)\"
 endif
 
 CPPFLAGS+=-DMODES_DUMP1090_VERSION=\"$(DUMP1090_VERSION)\"
-CFLAGS+=-O2 -g -Wall -Werror -W
+CFLAGS+=-O2 -g -Wall -W -fcommon
 LIBS=-lpthread -lm
 LIBS_RTL=`pkg-config --libs librtlsdr libusb-1.0`
 CC=gcc
```

We have removed the `-Werror` flag (we accept the truncated `snprintf()`) and we want the linking process to be compatible with `GCC <10`.

After that, build and install the binary:

```bash
dpkg-buildpackage -b
cd ..

# we see that it has been compiled for arm64 using our custom built librtlsdr

# WARNING: when asked to start dump1090-mutability via a service, press NO. The fr24feed service will take care of that already.
sudo dpkg -i dump1090-mutability_1.15~dev_arm64.deb
```

You can check if it works by running `sudo dump1090-mutability`, which should output something like:

```text
[...]
5d02011871d2a7;
CRC: 000003
RSSI: -32.2 dBFS
Score: 1000
Time: 1552640.58us
DF:11 AA:020118 IID:3 CA:5
 All Call Reply
  ICAO Address:  020118 (Mode S / ADS-B)
  Air/Ground:    airborne

*a0000a19bdba2922629c52116a20;
CRC: 020118
RSSI: -32.2 dBFS
Score: 1000
Time: 1554212.67us
DF:20 addr:020118 FS:0 DR:0 UM:0 AC:2585 MB:BDBA2922629C52
 Comm-B, Altitude Reply
  ICAO Address:  020118 (Mode S / ADS-B)
  Air/Ground:    airborne?
  Altitude:      15225 ft barometric

*5d02011871d2a7;
CRC: 000003
RSSI: -32.8 dBFS
Score: 1000
Time: 1577810.00us
DF:11 AA:020118 IID:3 CA:5
 All Call Reply
  ICAO Address:  020118 (Mode S / ADS-B)
  Air/Ground:    airborne
[...]
```

## Final step

The final step is to run the original FlightRadar installation script: `wget -qO- https://fr24.com/install.sh | sudo bash -s`.

Considering both `librtlsdr` and `dump1090-mutability` are alrady installed, this installation script will skip those steps.

Continue with the installation script, entering your e-mail and fr24 sharing key. Enable the service via `sudo systemctl enable fr24feed.service` and `sudo systemctl start fr24feed.service`.

When executing `journalctl -f`, you should see everything up and running:

```text
$ sudo systemctl restart fr24feed && journalctl -f
okt 31 11:20:18 raspberrypi sudo[5286]: pam_unix(sudo:session): session closed for user root
okt 31 11:20:25 raspberrypi sudo[5377]:    x : TTY=pts/0 ; PWD=/home/x ; USER=root ; COMMAND=/usr/bin/systemctl restart fr24feed
okt 31 11:20:25 raspberrypi sudo[5377]: pam_unix(sudo:session): session opened for user root(uid=0) by x(uid=1000)
okt 31 11:20:25 raspberrypi systemd[1]: Starting fr24feed.service - Flightradar24 Decoder & Feeder...
okt 31 11:20:25 raspberrypi unregister_kernel_modules.sh[5393]: rmmod: ERROR: Module dvb_usb_rtl28xxu is in use
okt 31 11:20:25 raspberrypi unregister_kernel_modules.sh[5394]: rmmod: ERROR: Module rtl2832 is in use
okt 31 11:20:25 raspberrypi unregister_kernel_modules.sh[5395]: rmmod: ERROR: Module e4000 is not currently loaded
okt 31 11:20:25 raspberrypi create_missing_directories.sh[5407]: chown: cannot access '/var/log/fr24feed': No such file or directory
okt 31 11:20:25 raspberrypi systemd[1]: Started fr24feed.service - Flightradar24 Decoder & Feeder.
okt 31 11:20:25 raspberrypi sudo[5377]: pam_unix(sudo:session): session closed for user root
okt 31 11:20:26 raspberrypi fr24feed[5412]: ______  _  _         _      _                    _              _____    ___
okt 31 11:20:26 raspberrypi fr24feed[5412]: |  ___|| |(_)       | |    | |                  | |            / __  \  /   |
okt 31 11:20:26 raspberrypi fr24feed[5412]: | |_   | | _   __ _ | |__  | |_  _ __  __ _   __| |  __ _  _ __`' / /' / /| |
okt 31 11:20:26 raspberrypi fr24feed[5412]: |  _|  | || | / _` || '_ \ | __|| '__|/ _` | / _` | / _` || '__| / /  / /_| |
okt 31 11:20:26 raspberrypi fr24feed[5412]: | |    | || || (_| || | | || |_ | |  | (_| || (_| || (_| || |  ./ /___\___  |
okt 31 11:20:26 raspberrypi fr24feed[5412]: \_|    |_||_| \__, ||_| |_| \__||_|   \__,_| \__,_| \__,_||_|  \_____/    |_/
okt 31 11:20:26 raspberrypi fr24feed[5412]:                __/ |
okt 31 11:20:26 raspberrypi fr24feed[5412]:               |___/
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]FR24 Feeder/Decoder
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Version: 1.0.54-0/generic
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Built on Sep 26 2025 11:14:25 (T202509261100/Linux/static_arm64)
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Running on: debian="13"
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Local IP(s): 192.168.1.214,fd5f:e931:42e6:cd19:7673:6e84:43c1:154f,fe80::db39:c2ea:7d20:a3a3
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Copyright 2012-2025 Flightradar24 AB
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]https://www.flightradar24.com
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]DNS mode: PING
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Automatic updates are ENABLED
okt 31 11:20:26 raspberrypi fr24feed[5412]: ERROR: rmmod: ERROR: Module dvb_usb_rtl28xxu is in use
okt 31 11:20:26 raspberrypi fr24feed[5412]: [I] [httpd]Server started, listening on :::8754
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]Reader thread started
okt 31 11:20:26 raspberrypi fr24feed[5412]: [master][i]Starting processing thread
okt 31 11:20:26 raspberrypi fr24feed[5412]: [reader][i]Initializing reader
okt 31 11:20:26 raspberrypi fr24feed[5412]: [main][i]MLAT data feed started
okt 31 11:20:26 raspberrypi fr24feed[5412]: [reader][i]Connecting to DVBT receiver via (exe:///usr/bin/dump1090-mutability  --raw --mlat)
okt 31 11:20:26 raspberrypi fr24feed[5412]: [mlat][i]Waiting for MLAT configuration
okt 31 11:20:26 raspberrypi fr24feed[5412]: [reader][i]Connected to the receiver, configuring
okt 31 11:20:26 raspberrypi fr24feed[5412]: [reader][i]Configured, processing messages
okt 31 11:20:26 raspberrypi kernel: r820t 12-003a: destroying instance
okt 31 11:20:26 raspberrypi kernel: dvb_usb_v2: 'Realtek RTL2832U reference design:1-1.3.1' successfully deinitialized and disconnected
okt 31 11:20:26 raspberrypi kernel: hwmon hwmon1: Undervoltage detected!
okt 31 11:20:27 raspberrypi fr24feed[5412]: [reader][i]Timestamp source changed from UNKNOWN to SYSTEM-UNCERTAIN
okt 31 11:20:27 raspberrypi fr24feed[5412]: [time][i]Synchronizing time via NTP
okt 31 11:20:27 raspberrypi fr24feed[5412]: [time][i]Time synchronized correctly, offset +0.002 seconds
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][i]Downloading configuration
okt 31 11:20:27 raspberrypi fr24feed[5412]: [main][i]Feed Network client started
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][d]Fetching configuration
okt 31 11:20:27 raspberrypi fr24feed[5412]: [reader][i]Timestamp source changed from SYSTEM-UNCERTAIN to SYSTEM-VALIDATED
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][i]configuring decoder
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][c]Max range AIR: 300.0nm
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][c]Max range GND: 80.0nm
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][i]configuration changed
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][i]defined 3 servers
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][c]Timestamps: optional
okt 31 11:20:27 raspberrypi fr24feed[5412]: [I] [stats]Stats thread started
okt 31 11:20:27 raspberrypi fr24feed[5412]: [I] Stopping ReceiverACSender threads for feed
okt 31 11:20:27 raspberrypi fr24feed[5412]: [I] Configured ReceiverACSender: 185.218.24.22:8099,185.218.24.23:8099,185.218.24.24:8099, feed: EHRD763, send_interval: 30s/30s, max age: 15s, send metadata: true, mode: 1, filtering: true
okt 31 11:20:27 raspberrypi fr24feed[5412]: [I] Network thread connecting to 185.218.24.22:8099 for feed EHRD763
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][n]EHRD763@185.218.24.22:8099/UDP
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][n]connecting
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][n]connected via UDP (fd 7)
okt 31 11:20:27 raspberrypi fr24feed[5412]: [feed][n]working
okt 31 11:20:32 raspberrypi kernel: hwmon hwmon1: Voltage normalised
okt 31 11:20:56 raspberrypi fr24feed[5412]: [feed][i]sent 4,0 AC
okt 31 11:21:26 raspberrypi fr24feed[5412]: [feed][n]ping 1
okt 31 11:21:27 raspberrypi fr24feed[5412]: [feed][i]sent 4,0 AC
okt 31 11:21:27 raspberrypi fr24feed[5412]: [feed][n]syncing stream result: 1
okt 31 11:21:57 raspberrypi fr24feed[5412]: [feed][n]ping 1
okt 31 11:21:57 raspberrypi fr24feed[5412]: [feed][i]sent 4,0 AC
okt 31 11:21:57 raspberrypi fr24feed[5412]: [feed][n]syncing stream result: 1
okt 31 11:22:27 raspberrypi fr24feed[5412]: [feed][n]ping 1
okt 31 11:22:27 raspberrypi fr24feed[5412]: [feed][i]sent 4,0 AC
okt 31 11:22:27 raspberrypi fr24feed[5412]: [feed][n]syncing stream result: 1
```
