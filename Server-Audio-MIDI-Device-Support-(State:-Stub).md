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

* The Server would first need to add a global setting in the Server Settings window, offering whether to enable physical I/O in addition to the always-enabled network audio/MIDI I/O. 
* Enabling either would allow the user the ability to a **single** physical audio and MIDI device.
* The user could be suggested to synchronize audio device clocks if possible (Word clock, AES/ABU, ADAT/Optical, etc.)
* The available I/O of the selected audio and MIDI devices could then become available to the client, to be shown in a new per-plugin(-chain) routing matrix view (see below)
* Devices that do not have a supported sample rate matching the current DAW session sample rate should be filtered from the list (if Servers are not currently privy to DAW session SR, sharing DAW session SR to Servers should be the first step here...)
* The Server Sound Card should be locked to the SR of the Client DAW session, and almost certainly the same Buffer Size as well.

## Client Side

* A new routing matrix view should be presented to the user for any plugin launched on a server that has its physical audio/MIDI I/O enabled. 

![routing-matrix](https://i.imgur.com/b5exZDp.png)

* This would allow routing audio and MIDI in any way specified in the Scenarios section above
* Custom routings should therefore be persisted by the DAW session on the client side, except in fallback conditions (see below)

# Fallback Behaviour

* For any server for which any custom audio/MIDI I/O routings are no longer possible, most commonly due to the hardware no longer being visible to the OS, the best fallback behaviour is probably to take no specific automatic action, alert the user, and allow them to fix it
* In scenarios where the user is migrating sessions from one distributed hardware setup to another, they will need to remap any dangling audio/MIDI I/O routings manually
* Overall, the design here should be fairly similar to Ableton Live's "missing audio samples" presenter, showing the user how many dangling audio/MIDI routings are left, and when all have been rectified for a given DAW session.





