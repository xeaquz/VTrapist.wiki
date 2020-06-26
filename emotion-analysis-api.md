# 1) Import module
--> from emotion import emotional_analysis

# 2) Create instance
Need 4 parameters.
sampling rate : video sampling rate

event size : the number of events

start time : video start time

user time : time when first biometric signal is detected about first event for each user

--> instance = emotional_analysis(sampling rate, event size, start time, user time)

# 3) Check parameters
You can check parameter which you typed

--> instance.print_info()

# 4) Set event time and video index by subject
Subject : Unpleasant, Pleasant, Neutral

timestamp at which the event occurs are stored in the list.

Also, the topics of the events are stored in order in the list.

--> instance.set_index_time()

# 5) Load data
Load GSR and Heart Rate data.
You can data through graph.
--> instance.load_data(file name)

# 6) filtering data
Eliminate noise in each data through Dtrend and Moving average filter

gsr_window = Moving average filter window size for gsr

gsr_order = dtrend order for gsr

hr_window = Moving average filter window size for heart rate

hr_order = dtrend order for heart rate

--> instance.filtering(gsr_window, gsr_order, hr_window, hr_order)

# 7) Categorize data by event's subject
First, compute average for data(3 seconds before event ~ When the event occurred)

Second, compute deviations using averaging using data(When the event occurred ~ 6 seconds after event)

Third, Divide the data according to the subject.

If heart rate, just divide the data for 3 seconds before event ~ 6 seconds after event according to the subject.

You just use this code.

--> instance.categorizing()

# 8) Analyze GSR Data
Analyze GSR and determine emotion.

You can check the analysis results at the bottom.

threshold : threshold for peak detection

If not initial user, the user-entered threshold do not affect the analysis results because use adaptive threshold.

--> instance.analyze_gsr(threshold)

# 9 ) Analyze Heart Rate
Analyze Heart Rate.

threshold : threshold for peak detection

distance : he peak is detected when it exceeds the distance.

After peak detection, compute heart rate.

--> instance.analyze_hr(threshold, distance)

# +) Check GSR analysis results
You can check analysis results.

--> instance.gsr_analysis_result()

# Code Examples
test = emotional_analysis(2000, 36, 8, 12)
test.print_info()
test.set_index_time()
test.load_data('data1.txt')
test.filtering(500, 5, 800, 5)
test.categorizing()
test.analyze_gsr(0.1)
test.analyze_hr(0.01, 500)

test2 = emotional_analysis(2000, 36, 8, 16)
test2.print_info()
test2.set_index_time()
test2.load_data('data2.txt')
test2.filtering(500, 5, 800, 5)
test2.categorizing()
test2.analyze_gsr(0.1)
test2.analyze_hr(0.01, 500)

When test2, apply adaptive threshold using initial user's max signal and threshold