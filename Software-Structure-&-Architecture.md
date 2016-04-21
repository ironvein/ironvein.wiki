# Software Structure & Architecture

IronVein is perhaps better described as a network communication protocol specification coupled with a logical system specification rather than an actual game. The client/server within the IronVein GitHub repository is nothing more than an example implementation of the protocol.

If any of you know Linux, you'll know what I mean when I say it works a little bit like the Wayland protocol in principle. This repository contains the equivalent of Weston.

Here follows a brief description of each specification.

## IronVein Communications Protocol

This is the bit required to allow IronVein systems to communicate. It details the ways in which clients (programs controlled by players) should communicate commands and information over a network to an IronVein server. It also details the way in which an IronVein server should communicate information about the playable world and its associated data back to the clients.

## IronVein Logical System

The IronVein logical system describes the way in which server systems should manipulate local playable world data in order to correctly simulate a functional IronVein game for players. It is involved with the details of the virtual game world and its components and the ways in which they interact with one-another.