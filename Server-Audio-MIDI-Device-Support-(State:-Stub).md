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

* The Server would first need to add a global setting in the Server Settings window, offering the standard JUCE AudioDeviceSelector CPanel to enable physical I/O in addition to the always-enabled network audio/MIDI I/O. [DONE]

## Client Side
* Client needs to query Server for available IO options 
* Will make custom Message<GetAudioIO> and Message<GetMIDIIO> queries to Server to display routing options on Client side
* A new routing matrix view can then be presented to the user for any plugin launched on a server that has its physical audio/MIDI I/O enabled. 

![routing-matrix](https://i.imgur.com/b5exZDp.png)

* This would allow routing audio and MIDI in any way specified in the Scenarios section above
* Custom routings can then be persisted by the DAW session on the client side
* Will add error handling for likely error scenarios of Server's Audio or MIDI devices being off, disconnected, etc.

# Initial Testing Setup

## Client (Intel-based tower)

1. macOS Sequoia
2. Windows 11
3. Ubuntu Studio

## Servers
1. M4 Mac Mini or M2-Pro MBP
2. Windows 10 machine with Nvidia 3060 for testing GPU support

## Sound Cards
* All machines will use a MOTU Ultralite MK3 Hybrid
