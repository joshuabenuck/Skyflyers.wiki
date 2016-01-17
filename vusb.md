This page describes the classes provided by the vusb-analyzer codebase. It may be useful as a common data model for the usb passthrough code.

## General Notes

  * Not much of the code has GTK / UI dependencies. This has made it easy to get running in a unit testing environment.
  * There are two to three different parsing schemes employed. The DescriptorGroup uses the Struct module. The SetupPacket uses direct struct references, manual byte extraction, and Struct.EnumDict. The UsbmonLogParser uses manual byte extraction with magic number / value comparisons.
  * There are places where the dependency inversion principle is violated. Callbacks will need to be introduced to break the tight coupling in the current code. For example, Device knows about ControlDescriptor and vice versa.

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

Contains majority of actual UI code. The non-UI code parses log files into event objects and then creates an internal model (rooted at Bus) which is then walked to populate the event objects with more data by decoding various packets.

Event objects contain the following interesting properties by the end of this:

  * 0, Time: " %.06fs "%event.timestamp + "fr.%d "%event.frame + ":%d "%event.lineNumber
  * 1, Device: str(event.dev)
  * 2, Transfer: event.getTransferString()
  * 3, Transfer Icon: Style.directionIcons[event.dir]
  * 4, Setup: event.getHexSetup() or '' + "   "
  * 5, Data (summary): "Status: %s"%event.status or event.getHexDump(summarize=True)
  * 6, Decoded (summary): event.decodedSummary
  * 7, Color name: 
  * 8, Data length: % "0x04X" %(event.datalen or 0)
  * 9, Event object: event

Other properties:

  * event.data
  * event.time
  * event.hasSetupData()
  * event.isDataTransaction()