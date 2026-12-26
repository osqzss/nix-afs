# Nix: A Standalone Lunar Navigation Receiver on PlutoSDR

Nix is a standalone receiver for the LunaNet Augmented Forward Signal (AFS), the S-band navigation signal planned for users on and around the Moon. Unlike GNSS signals such as GPS and Galileo, which are broadcast mainly in the L band (about 1.2 to 1.6 GHz), AFS is transmitted at 2492.028 MHz.

Nix turns the PlutoSDR from a PC-connected radio front end into a complete lunar navigation receiver. The PlutoSDR tunes directly to the S-band signal, the FPGA performs signal acquisition and correlation, and the on-board ARM processor handles tracking, navigation message decoding and positioning. No PC is needed for signal processing.

Nix is named after a moon of Pluto, which takes its name from Nyx, the Greek goddess of night.
