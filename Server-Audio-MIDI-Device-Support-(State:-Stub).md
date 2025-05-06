# Overview

This feature will enable a single audio and/or MIDI interface on the server to be used instead of network audio/MIDI.
It will offer a routing matrix on a per-plugin(-chain) basis. It will not allow splicing of any signals across both network/physical I/O, at least until the specification below is relatively stable.

## Legend

State: Stub         | Feature Development Planning Stage

State: Experimental | Support on kcoul fork

State: Alpha        | Support on upstream fork, no release yet

State: Beta         | Support on upstream fork with release out

# Scenarios

## AudioGridderFX

There are four scenarios for AudioGridderFX:

1. Full-duplex (already implemented) scenario: Input audio is received over network, processed audio is sent back to client over network
2. Half-duplex scenario 1: Input audio is received over network, processed audio is sent to output on server's audio card
3. Half-duplex scenario 2: Input audio is received from server's audio card, processed audio is sent back to client over network
4. 0-duplex scenario: Input audio is received from server's audio card, processed audio is sent to output on server's audio card

## AudioGridderInst

AudioGridderInst has a 2x2 matrix of scenarios:

1. Instrument audio can be either sent back over network, or sent to output on server's audio card
2. Instrument's MIDI input could be either from network, or from server's MIDI interface

## AudioGridderMidi

AudioGridderMidi has the same four scenarios as AudioGridderFX, but for MIDI.

# Interface Design

## Server Side

* The Server would first need to add a global setting in the Server Settings window, offering whether to enable physical I/O in addition to the always-enabled network audio/MIDI I/O. [DONE]
* Enabling either would allow the user the ability to a **single** physical audio and MIDI output device. Multiple MIDI input devices should not be a problem - this is the same convention as JUCE's AudioDeviceSelector, which will be used for initial testing, and possibly kept if the options offered don't cause problems in this usage scenario. 
* The user could be suggested to synchronize audio device clocks if possible (Word clock, AES/ABU, ADAT/Optical, etc.) - testing with two MOTU UltraLite mk3's to start with - the server will take clock over ADAT from the client.
* The available I/O of the selected audio and MIDI devices could then become available to the client, to be shown in a new per-plugin(-chain) routing matrix view (see below)
* For initial testing, it will be the responsibility of the user to select a device sample rate that matches that of the client's. Later on we can lock rates by sending signals from the client to all connected servers
* It is currently unclear whether Buffer Sizes should be locked as well, as one use-case would be to enable lowering buffer sizes by distributing work across machines, and it may not be possible to hit rock-bottom on all machines for various reasons - testing is needed to see what the behaviour will be when buffer sizes don't match, and we can lock them if we're seeing issues.

## Client Side

* A new routing matrix view should be presented to the user for any plugin launched on a server that has its physical audio/MIDI I/O enabled. 

![routing-matrix](https://i.imgur.com/b5exZDp.png)

* This would allow routing audio and MIDI in any way specified in the Scenarios section above
* Custom routings should therefore be persisted by the DAW session on the client side, except in fallback conditions (see below)

# Fallback Behaviour

* For any server for which any custom audio/MIDI I/O routings are no longer possible, most commonly due to the hardware no longer being visible to the OS, the best fallback behaviour is probably to take no specific automatic action, alert the user, and allow them to fix it
* In scenarios where the user is migrating sessions from one distributed hardware setup to another, they will need to remap any dangling audio/MIDI I/O routings manually
* Overall, the design here should be fairly similar to Ableton Live's "missing audio samples" presenter, showing the user how many dangling audio/MIDI routings are left, and when all have been rectified for a given DAW session.

# Initial Testing Setup

## Client (Intel-based tower)

1. macOS Sequoia
2. Windows 11
3. Ubuntu Studio

## Servers
1. M4 Mac Mini
2. Windows 10 machine with Nvidia 3060 for testing GPU support
3. Raspberry Pi 5

## Sound Cards
* All machines will use a MOTU Ultralite MK3 Hybrid, except the Raspberry Pi
* RPi will initially use a HifiBerry DAC+ ADC Pro hat, and later a Studio DAC8x



