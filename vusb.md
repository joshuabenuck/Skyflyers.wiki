This page describes the classes provided by the vusb-analyzer codebase.

## Log

Provides log file parsers for various log file formats. Requires Types. Has UI deps for the Queue, Sink, and Follower classes.

## Decode

Provides decoders for common USB packets. Requires Types and Struct. Minimal UI code at the bottom.

## Types

Requires Struct. Color is not strictly tied to a UI lib, but is essentially a UI class. Consider moving it to Style.

## Struct

Provides a helpful way to parse hex strings. Bottom of dependency stack. No UI code.

## Style

Essentially a UI class though no direct UI lib dependency. Requires Types.Color.

## View

Contains majority of actual UI code.