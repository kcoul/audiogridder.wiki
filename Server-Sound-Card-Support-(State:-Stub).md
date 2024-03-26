# Overview

Feature implementation will have three development stages, which will move in parallel with feature quality stages:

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






