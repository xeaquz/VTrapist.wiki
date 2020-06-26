# 1) Import module
--> from emotion import emotional_analysis

<img width="324" alt="1" src="https://user-images.githubusercontent.com/44634582/85876291-77602a80-b810-11ea-9642-a1177e5d0f4a.png">

# 2) Create instance
Need 4 parameters.
sampling rate : video sampling rate

event size : the number of events

start time : video start time

user time : time when first biometric signal is detected about first event for each user

--> instance = emotional_analysis(sampling rate, event size, start time, user time)

<img width="336" alt="2" src="https://user-images.githubusercontent.com/44634582/85876333-8515b000-b810-11ea-9c35-b0a5cb2170c5.png">

# 3) Check parameters
You can check parameter which you typed

--> instance.print_info()

**!!  image 3  !!**

**!!  image 13 !!**

# 4) Set event time and video index by subject
Subject : Unpleasant, Pleasant, Neutral

timestamp at which the event occurs are stored in the list.

Also, the topics of the events are stored in order in the list.

--> instance.set_index_time()

**!!  image 4  !!**

**!!  image 14 !!**

# 5) Load data
Load GSR and Heart Rate data.
You can data through graph.
--> instance.load_data(file name)

**!!  image 5  !!**

**!!  image 15 !!**

# 6) filtering data
Eliminate noise in each data through Dtrend and Moving average filter

gsr_window = Moving average filter window size for gsr

gsr_order = dtrend order for gsr

hr_window = Moving average filter window size for heart rate

hr_order = dtrend order for heart rate

--> instance.filtering(gsr_window, gsr_order, hr_window, hr_order)

**!!  image 6  !!**

# 7) Categorize data by event's subject
First, compute average for data(3 seconds before event ~ When the event occurred)

Second, compute deviations using averaging using data(When the event occurred ~ 6 seconds after event)

Third, Divide the data according to the subject.

If heart rate, just divide the data for 3 seconds before event ~ 6 seconds after event according to the subject.

You just use this code.

--> instance.categorizing()

**!!  image 7  !!**

# 8) Analyze GSR Data
Analyze GSR and determine emotion.

You can check the analysis results at the bottom.

threshold : threshold for peak detection

If not initial user, the user-entered threshold do not affect the analysis results because use adaptive threshold.

--> instance.analyze_gsr(threshold)

**!!  image 8  !!**

**!!  image 16 !!**

**!!  image 17 !!**

# 9 ) Analyze Heart Rate
Analyze Heart Rate.

threshold : threshold for peak detection

distance : he peak is detected when it exceeds the distance.

After peak detection, compute heart rate.

--> instance.analyze_hr(threshold, distance)

**!!  image 9  !!**

**!!  image 18  !!**

# +) Check GSR analysis results
You can check analysis results.

--> instance.gsr_analysis_result()

**!!  image 10  !!**

**!!  image 19 !!**

# Code Examples
**!!  image 11  !!**

**!!  image 12  !!**


When test2, apply adaptive threshold using initial user's max signal and threshold