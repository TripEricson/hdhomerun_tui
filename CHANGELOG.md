# Changelog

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
