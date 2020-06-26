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
--> instance.set_index_time()

# 5) Load data
Load GSR and Heart Rate data
--> instance.load_data(file name)

# 
