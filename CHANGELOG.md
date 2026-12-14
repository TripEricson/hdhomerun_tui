# Changelog

## 0.9.4
- `t` tunes the current channel as Auto, ATSC 1.0 or ATSC 3.0, for stations that are slow to lock or found as the wrong standard. It's kept per channel (the arrows, seek and the channel prompt use it) until you quit or change the channel map. At the channel prompt, `3:34` or `1:34` does the same in one go.

##0.9.3

- USB ATSC 1.0 tuners on standard Linux DVB drivers (Hauppauge HVR-955Q, HVR-850/950, AVerMedia A868 and others), shown as DVB-0, DVB-1…; signal levels scaled per tuner by usb_tuners.conf (AtscInfo's format; ~/.config/hdhr-tuners/usb_tuners.conf for your own entries)
- USB tuners (HDTV Mate too) now show the TSID and program list on ATSC 1.0, read from the PAT and PSIP
- HDTV Mate: ATSC 1.0 signal quality on the HDHomeRun's scale (50% at 16 dB, 100% at 32 dB)

## 0.9.2
- `-d <id>` option to list only one HDHomeRun, by device ID (Luke Jenkins)
- `-v` option to write a debug log to hdhomerun_tui.log (Luke Jenkins)
- Long option names (`--ip`, `--device`, `--verbose`, `--help`) (Luke Jenkins)
- Fix: cxd28xx tuners could fail to tune ATSC 3.0 stations that take more than
  about 1.5 seconds to lock, such as weaker signals. Automatic tuning kept
  switching between 8VSB and ATSC 3.0; it now stays on ATSC 3.0 once L1 is
  decoded, and never switches during a capture.

## 0.9.1
- New tuner abstraction layer (tuner.h); HDHomeRun support moved to tuner_hdhr.c
- Support for USB ATSC 3.0 tuners on the cxd28xx driver (tuner_cxd28xx.c)
- Updated L1 detail parser (also used by RENDER 0.4.1)
- `-i <ip>` option to connect directly to a device without discovery

## 0.9.0
- First public release
