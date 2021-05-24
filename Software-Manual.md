This page explains a test session walkthrough and data collection.
# Table of Contents
- [Test Session](#test-session)
  * [Play test data](#play-test-data)
  * [Determine frequency bands](#determine-frequency-bands)
  * [Load EEG streams and select channels](#load-eeg-streams-and-select-channels)
  * [Parametrize connectivity analysis](#parametrize-connectivity-analysis)
  * [Normalization](#normalization)
  * [Other options](#other-options)
  * [Start the session](#start-the-session)
  * [Stop the session](#stop-the-session)
- [Output Collection](#output-collection)
  * [Recording data with LabRecorder](#recording-data-with-labrecorder)
  * [Reading data with pyxdf](#reading-data-with-pyxdf)
    + [Connectivity values: *Rvalues*](#connectivity-values---rvalues-)
    + [Power values: *Powervals*](#power-values---powervals-)

# Test Session
The following steps describe a test session using randomly generated data or pre-recorded test data. In the Test Session, users can explore HybridHarmony without connecting to headsets. Users have the option to use the default setting of HybridHarmony, by simply following steps 1,2,4,11 (**Play test data, Load EEG streams and select channels, Start the session**). Users can also customize the settings, and we provide details on the parameters below in the walkthrough. 
## Play test data
1. Click **play a random signal for testing** from the **Tools** menu.![alt text](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/walkthrough1.png)
2. **Console** will display the following message.![alt text](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/walkthrough2.png)
## Determine frequency bands
<img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/freq.png" width="400"><br />
3. Modify the table **Frequency bands for analysis** based on frequency bands of interest to the user. <br />
- The table has the following columns: 
  - **Freq. Band**: Name of the frequency band.
  - **Min. Freq.**: The lower bound frequency for the band.
  - **Max. Freq.**: The upper bound frequency for the band.
  - **weight**: Weighting factor of the current band. Connectivity values will be multiplied by this factor and so the factor should not exceed 1.
- The default setting has three frequency bands: theta (4-8 Hz), alpha (8-12 Hz) and beta (12-20 Hz), with weighting factors of 1. 
## Load EEG streams and select channels 
![alt text](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add1.png)<br />
4. Once finishing modifying the frequency bands table, click the button **1. load LSL streams**, and **Input data streams** should display the available EEG streams.<br />
- if **play a random signal for testing** was clicked in step 1, the table should display two EEG streams with 32 channels and 60 Hz sampling rate. Alternatively, if **play a sample recording for testing** was clicked in step one, then there should be 4 streams with 4 channels and 256 Hz sampling rate. <br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add3.png" width="400">
- The table **Input data streams** has the following *non-editable* columns:
![alt text](https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add3.png)<br />
  - **Stream ID**: Name of the EEG stream, corresponding to the 'Source_ID' field in the LSL stream info.
  - **channel count**: Number of channels, corresponding to the 'channel_count' field in the LSL stream info.
    - Note that depending on the EEG systems, the received channels can include non-EEG ones such as counter and/or other meta-data (e.g. HybridHarmony receives 18 channels from EMOTIV-EPOC+, but the first three and the last one channels are meta-data, leaving only 14 viable EEG channels). These channels should be excluded from analysis by modifying the cells (see later steps).
  - **sampling rate**: sampling rate of the EEG streams, corresponding to the 'nominal_srate' field in the LSL stream info.
- The table also contains the following *editable* columns, corresponding to frequency band names that users typed in table **Frequency bands for analysis**:<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/freq_input.png" width="400"><br />
  - **theta channels**: Channel numbers to use for computing connectivity values in the theta band.
  - **alpha channels**: Channel numbers to use for computing connectivity values in the alpha band.
  - **beta channels**: Channel numbers to use for computing connectivity values in the beta band.
- The channel number cells can be modified uniformly for all subjects. Channel numbers should be formatted with semicolons and comas. For example '6:10,1:3,16,31' means selecting channels 1, 2, 3, 6, 7, 8, 9, 10, 16, 31.
## Parametrize connectivity analysis
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/walkthrough4.png"><br />
5. Select **Connectivity Type**.
- **Connectivity Type** determines how the connectivity values are averaged acrosss electrode pairs. If “connectivity type” is “one-to-one”, only electrode pairs in the matching position are considered (e.g., Fp1 channel of participant A is 224 only paired with Fp1 of participant B and C, etc.); alternatively, if it’s set to “all-to-all”, all electrode pairs are considered in the averaging.
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/walkthrough5.png"><br />
6. Select **Connectivity metric**.
- **Connectivity metric** determines the synchrony calculation between two signals. "PLV" stands for Phase Locking Value, "CCorr" stands for Circular Correlation Coefficients. Refer to the paper for further explanation.<br />
7. Set **Window size**, the length of data segment to compute synchrony over. This value should be between 2 and 10 seconds. Default is 3 seconds.
## Normalization 
- Normalization of connectivity values is implemented with two options: manual normalization (labeled as “Manual”) and baselining with a pre-recorded file (labeled as “from file”). With a Min-Max normalization method, the user can use either of the options, or a mixture of both with a weighting factor adjusted by the slider “Weight”. The minimum and maximum limits are then weighted between the “Manual” and “from file” options.<br />
8. To use "manual" option: type in field "Manual Min." and "Max.". These two numbers determine the minumum and maximum of the "manual" option. Values exceeding the limits will be clamp to 0 or 1.<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add2.png"><br />
9. (optional) To use "from file" option: Click **Open...** to open a pre-recorded .xdf file (on how to record, refer to [Recording Data with LabRecorder](#recording-data-with-labrecorder)), <br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/norm2.png"><br />
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/norm3.png" width="400"><br />
and then click **compute** to compute minimum and maximum of the "from file" option. <br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/norm4.png"><br /><br /> 
10. If successful, **Console** should display the following message specifying the connectivity marker ID, info ("RValues"), number of frequency bands, and data shape (n_freq, n_timepoint). Meanwhile, "Min." and "Max." labels in "from file" option should be updated to reflect minimum and maximum computed from the baseline file.
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/norm5.png"><br />
11. Adjust the **weight** slider to determine the overall "Min." and "Max.". The leftmost side means 100% "manual" option and 0% "from file" option; the rightmost side means 0% "manual" option and 100% "from file" option. In case where "from file" option is empty, the slider simply adjusts the "manual" minimum and maximum values. <br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/walkthrough6.png"><br />
## Other options
12. Checkbox **sending through OSC** determines whether connectivity values are sent through [Open Sound Control](http://opensoundcontrol.org/). **OSC IP address** and **OSC port** are used to transport data.
13. Checkbox **sending power values** determines whether individual partipants' power values are sent through LSL outlet. Refer to [Reading data with pyxdf](#reading-data-with-pyxdf) for output details.
14. Checkbox **Display connectivity values** determines whether to display connectivity values in the box below once the analysis starts.
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add4.png"><br />
## Start the session
15. Click **2.start analysis** to start the analysis. Refer to [Reading data with pyxdf](#reading-data-with-pyxdf) for details on the output. **Console** should display the following message, and the right side box should start updating connectivity values. Note that when analysis is running, all fields are non-editable.
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add5.png"><br />
## Stop the session
16. click **stop analysis** to stop the analysis. **Console** should display the following message. All fields will become editable again.
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add7.png"><br />
17. Click **stop generating** from the **Tools** menu. This will stop the incoming test data.
<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/add6.png"><br />

# Output Collection
## Recording data with LabRecorder
EEG streams and Hybrid Harmony output can be recorded using [LabRecorder](https://github.com/labstreaminglayer/App-LabRecorder/tree/c9a417f025552ad6b95aa747631dcd4f9d26f3b2).
1. Download [Labrecorder release](https://github.com/labstreaminglayer/App-LabRecorder/releases/tag/v1.14.0) according to the user's system.
2. While the analysis is running in Hybrid Harmony, open Labrecorder and select the relevant streams. In the example below, two EEG streams, connectivity values (*RValues*) and power values (*Powervals*) are selected. 
* Note that in order to record a baseline file to use in [Normalization](#normalization), *RValues* must be selected.<br /><img src="https://github.com/RhythmsOfRelating/HybridHarmony/blob/master/tutorial/recorder.png"><br />
3. Modify **Study Root** to change the destination path.
4. Click **Start**.
## Reading data with pyxdf
xdf files recorded from Labrecorder can be read using [pyxdf](https://github.com/xdf-modules/pyxdf). Each recorded stream is then represented as a python dictionary. Here, we describe the output from Hybrid Harmony using the nested dictionary format according to pyxdf (unimportant dictionary entries are omitted). An example using pyxdf can be found [here](https://github.com/xdf-modules/pyxdf/blob/master/pyxdf/example.py).
### Connectivity values: *Rvalues*
* info
  * name: 'Rvalues'
  * type: 'Markers'
  * channel_count (see [notes](#Notes-1)): [an integer number that equals to number of [frequency bands](#determine-frequency-bands) times the number of connections)]
  * channel_format: float32
  * source_id: [a unique string representing the stream]
  * nominal_srate (see [notes](#Notes-1)): 0
  * desc
    * mappings
      * mapping (see [notes](#Notes-1)): [a dictionary describing each connection]
* time_stamps: [a vector representing time stamps]
* time_series: [a matrix of shape (n_timestamps, channel_count)]
#### Notes-1
* *nominal_srate* is zero. This is because Hybrid Harmony output does not have a nominal sampling rate. From experience, it roughly outputs at 3 Hz. 
* The dictionary structure corresponds to the code in [example](https://github.com/xdf-modules/pyxdf/blob/master/pyxdf/example.py). For example, *channel_count* and *mapping* information can be accessed as such:
```
channel_count = stream['info']['channel_count']
mapping = stream['info']['desc'][0]['mappings'][0]['mapping']
```
* To recover information about *channel_count*, combine *mapping* and frequency bands (not saved here). <br /> For example, if we have three connections in *mapping*: 'from subj_A to subj_B', 'from subj_A to subj_C', 'from subj_B to subj_C', and three frequency bands: theta, alpha, beta, then we should have 9 (3x3) channels. <br /> In order, these channels are: A_to_B_theta, A_to_B_alpha, A_to_B_beta, A_to_C_theta, A_to_C_alpha, A_to_C_beta, B_to_C_theta, B_to_C_alpha, B_to_C_beta.
### Power values: *Powervals*
* info
  * name: 'Powervalues'
  * type: 'Markers'
  * channel_count (see [notes](#Notes-2)): [an integer number that equals to n_freq_bands x n_subjects x n_EEG_channel_count]
  * channel_format: float32
  * source_id: [a unique string representing the stream]
  * nominal_srate: 0
  * desc
    * subjects: [a list of strings representing subjects' IDs]
* time_stamps: [a vector representing time stamps]
* time_series (see [notes](#Notes-2)): [a matrix of shape (n_timestamps, channel_count)]
#### Notes-2
* Since power is computed for all EEG channels, subjects, and frequency bands, *channel_count* equals to the product of all three dimensions.
* To recover the matrix format, reshape *time_series* into (n_freq_bands, n_subjects, n_EEG_channel_count):
```
time_series = stream['time_series'].reshape((n_freq_bands, n_subjects, n_EEG_channel_count))
```