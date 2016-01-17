This page describes the classes provided by the vusb-analyzer codebase. It may be useful as a common data model for the usb passthrough code.

## Decode

Provides decoders for common USB packets. Requires Types and Struct. Minimal UI code at the bottom.

  * Top level module. Contains Bus which is the directing class for the rest of the module.
  * A Bus contains a DecoderFactory which is then threaded through the other classes upon creation / delegation.

## Log

Provides log file parsers for various log file formats. Requires Types. Has UI deps for the Queue, Sink, and Follower classes.

  * Provides a UsbmonLogParser which parses out the bits needed to create a Transaction object. Anything not needed by that class is discarded.
  * Data is currently lost during parsing. It would not be possible to recreate the same line with the data contained within the object post parsing.
  * The class is basically one big parse method. It can almost be thought of as a big factory method for Transaction objects (which are pushed onto a Queue).

## Types

Requires Struct. Color is not strictly tied to a UI lib, but is essentially a UI class. Consider moving it to Style.

  * Contains an Event class. The main (only?) child class is Transaction which is required by Bus and friends.

## Struct

Provides a helpful way to parse hex strings. Bottom of dependency stack. No UI code.

  * Basically a thin wrapper around the struct module. Makes it easier to parse a certain number of bytes in a stream, returning the rest of the string and storing the value in self._value.

## Style

Essentially a UI class though no direct UI lib dependency. Requires Types.Color.

## View

Contains majority of actual UI code.