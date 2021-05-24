This page explains the Python modules in the [src](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src) folder.

# Overview
The program consists of a main program [main_GUI.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/main_GUI.py) that builds the GUI and implements GUI interactions, and three folders performing different functionalities: [acquisition](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/acquisition), [analysis](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/acquisition) and [support](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/support) .

## Acquisition 
[Acquisition](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/acquisition) retrieves incoming EEG stream information and stores the data in a buffer. Upon initialization, a Discovery object ([discovery.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/acquisition/discovery.py)) takes a Stream object ([stream.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/acquisition/stream.py)) which in turn takes a Buffer object ([acquisition/buffer.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/acquisition/buffer.py)). The Discovery class resolves incoming EEG streams and contains Stream objects that take the information to create placeholders (buffer) for data. The Stream object, when the function [pull()](https://github.com/RhythmsOfRelating/HybridHarmony/blob/e2887d436b9f431b7f36eebab89f95323d85b1a9/src/acquisition/stream.py#L78) is called, will actively retrieve the data chunk and save in its buffer, a Buffer object.

* [discovery.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/acquisition/discovery.py): class representing the available LSL stream information and incoming data. 
* [stream.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/acquisition/stream.py): class representing a LSL stream inlet and saving incoming data to a Buffer object.
* [buffer.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/acquisition/buffer.py): class for storing data.

## Analysis
[Analysis](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis) takes data from the Acquisition module and performs connectivity analysis on the data. Upon initialization, an Analysis object ([analysis.py](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis/analysis.py)) takes a Discovery object and creates a Buffer object ([analysis/buffer.py](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis/buffer.py)) and a Correlation object ([correlation_perFreq.py](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis/correlation_perFreq.py)). As Buffer continues to update data chunks, the Correlation object performs analysis on the Buffer, and returns connectivity values.

* [analysis.py](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis/analysis.py): class initializing connectivity analysis.
* [buffer.py](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis/buffer.py): class pulling and cleaning data from Discovery object.
* [correlation_perFreq.py](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/analysis/correlation_perFreq.py): class computing connectivity values.

## Support
[Support](https://github.com/RhythmsOfRelating/HybridHarmony/tree/master/src/support) consists of two independent modules that only interact with the main program (main_GUI.py). The SampleGeneration ([samplegeneration.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/support/samplegeneration.py)) object starts a thread that generates simulated LSL EEG streams. The xdf function ([xdf.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/support/xdf.py)) is used to read .xdf files.
* [samplegeneration.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/support/samplegeneration.py): class creating a thread to generate simulated LSL streams
* [xdf.py](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/src/support/xdf.py): an importer for multi-stream XDF. This is an earlier version of the python module [pyxdf](https://github.com/xdf-modules/pyxdf)
