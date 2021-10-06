# 1) Import module
--> **from emotion import emotional_analysis**

<img width="324" alt="1" src="https://user-images.githubusercontent.com/44634582/85876291-77602a80-b810-11ea-9642-a1177e5d0f4a.png">

# 2) Create instance
Need 4 parameters.
sampling rate : video sampling rate

event size : the number of events

start time : video start time

user time : time when first biometric signal is detected about first event for each user

--> **instance = emotional_analysis(sampling rate, event size, start time, user time)**

<img width="336" alt="2" src="https://user-images.githubusercontent.com/44634582/85876333-8515b000-b810-11ea-9c35-b0a5cb2170c5.png">

# 3) Check parameters
You can check parameter which you typed

--> **instance.print_info()**

<img width="138" alt="3" src="https://user-images.githubusercontent.com/44634582/85876334-8515b000-b810-11ea-8dd2-02882e13c088.png">

<img width="822" alt="13" src="https://user-images.githubusercontent.com/44634582/85876324-82b35600-b810-11ea-901d-ffa3272b9ce1.png">

# 4) Set event time and video index by subject
Subject : Unpleasant or Pleasant, Neutral

timestamp at which the event occurs are stored in the list.

Also, the topics of the events are stored in order in the list.

--> **instance.set_index_time()**

<img width="222" alt="4" src="https://user-images.githubusercontent.com/44634582/85876335-85ae4680-b810-11ea-9982-5d28162585e4.png">

<img width="805" alt="14" src="https://user-images.githubusercontent.com/44634582/85876326-834bec80-b810-11ea-8dbc-9dac2870132b.png">

# 5) Load data
Load GSR and Heart Rate data.

You can data through graph.

--> **instance.load_data(file name)**

<img width="252" alt="5" src="https://user-images.githubusercontent.com/44634582/85876337-85ae4680-b810-11ea-97ec-28ff0a041fd0.png">
<br>
<img width="471" alt="15" src="https://user-images.githubusercontent.com/44634582/85876327-834bec80-b810-11ea-8ef3-47bcb6ca2426.png">

# 6) filtering data
Eliminate noise in each data through Dtrend and Moving average filter

gsr_window = Moving average filter window size for gsr

gsr_order = dtrend order for gsr

hr_window = Moving average filter window size for heart rate

hr_order = dtrend order for heart rate

--> **instance.filtering(gsr_window, gsr_order, hr_window, hr_order)**

<img width="270" alt="6" src="https://user-images.githubusercontent.com/44634582/85876340-8646dd00-b810-11ea-8aa0-5a1be693ec75.png">

# 7) Categorize data by event's subject
First, compute average for data(3 seconds before event ~ When the event occurred)

Second, compute deviations using averaging using data(When the event occurred ~ 6 seconds after event)

Third, Divide the data according to the subject.

If heart rate, just divide the data for 3 seconds before event ~ 6 seconds after event according to the subject.

You just use this code.

--> **instance.categorizing()**

<img width="208" alt="7" src="https://user-images.githubusercontent.com/44634582/85876343-86df7380-b810-11ea-9930-a43ffa15fe02.png">

# 8) Analyze GSR Data
Analyze GSR and determine emotion.

You can check the analysis results at the bottom.

threshold : threshold for peak detection

If not initial user, the user-entered threshold do not affect the analysis results because use adaptive threshold.

--> **instance.analyze_gsr(threshold)**

<img width="208" alt="8" src="https://user-images.githubusercontent.com/44634582/85876345-86df7380-b810-11ea-8bbe-92703cc51d30.png">
<br>
<img width="369" alt="16" src="https://user-images.githubusercontent.com/44634582/85876328-83e48300-b810-11ea-8ffe-befca660d5e3.png">
<br>
<img width="175" alt="17" src="https://user-images.githubusercontent.com/44634582/85876329-83e48300-b810-11ea-8b17-60b54fbc0cb5.png">

# 9 ) Analyze Heart Rate
Analyze Heart Rate.

threshold : threshold for peak detection

distance : he peak is detected when it exceeds the distance.

After peak detection, compute heart rate.

--> **instance.analyze_hr(threshold, distance)**

<img width="240" alt="9" src="https://user-images.githubusercontent.com/44634582/85876314-80e99280-b810-11ea-9f17-e220f2b15a80.png">
<br>
<img width="469" alt="18" src="https://user-images.githubusercontent.com/44634582/85876330-847d1980-b810-11ea-9ae9-078770d82dfb.png">

# +) Check GSR analysis results
You can check analysis results.

--> **instance.gsr_analysis_result()**

<img width="239" alt="10" src="https://user-images.githubusercontent.com/44634582/85876318-821abf80-b810-11ea-8728-bccc16420c65.png">
<br>
<img width="296" alt="19" src="https://user-images.githubusercontent.com/44634582/85876331-847d1980-b810-11ea-828e-a602288b304f.png">

# Code Examples
<img width="316" alt="11" src="https://user-images.githubusercontent.com/44634582/85876320-821abf80-b810-11ea-8fd4-7891b660a58d.png">
<br>
<img width="323" alt="12" src="https://user-images.githubusercontent.com/44634582/85876723-184ee580-b811-11ea-904f-81d9d03946dc.png">


When test2, apply adaptive threshold using initial user's max signal and threshold