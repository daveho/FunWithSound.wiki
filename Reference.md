This page documents the methods provided by the Composer class.  It assumes that you are familiar with the basic concepts introduced in the [[Basics]] page.

# Creating Instruments

The variants of the `instr` and `percussion` methods are used to create Instruments.

Method | Description
------ | -----------
instr(patch) | Create an Instrument from specified MIDI patch using the default Gervill instrument sounds
instr(fileName) | Create an Instrument by loading a soundfont specified by the specified filename, using the soundfont's default instrument
instr(fileName,patch) | Create an Instrument by loading a soundfont specified by the given filename, using specified MIDI patch
percussion() | Create a percussion Instrument using Gervill's default percussion sounds
percussion(fileName) | Create a percussion Instrument by loading a soundfont specified by the given filename