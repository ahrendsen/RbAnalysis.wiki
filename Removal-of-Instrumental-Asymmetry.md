# Introduction: 4 Possible Methods
The asymmetry data which we collected has an instrumental asymmetry associated with it that varies from day-to-day as can be seen in the image below.
![allEligibleAssymetries](https://user-images.githubusercontent.com/6043860/153934447-f5506cf1-bcbc-4ed4-be22-aaac50858a3e.png)
Look, for example, at the measurements immediately before and after the "12-15" line. 
An even more extreme example is seen on the "01-20" line.
The asymmetry we are trying to measure won't change value from day to day like that, so we need a way to remove the instrumental asymmetry which causes this shift from our measurement.

Since the data we collected for these signal measurements also has a number of associated measurements which we expect to give us zero asymmetry, we should be able to subtract these from the signal measurements to remove the instrumental asymmetry. The issue is that we collected so many different kinds of background that there are many options for how to accomplish this.

I see four different ways in which we could proceed.
 1. Take the "chiral difference." That is, calculate: 
    
    [D, 1.5 GHz, -9 V] - [L, 1.5 GHz, -9 V]
 2. Subtract the Off-Resonance data from the On-Resonance data. That is:

    [D, 1.5 GHz, -9 V] - [D, 12 GHz, -9 V]
 3. Subtract the positive bias data from the negative bias data. That is:
 
    [D, 1.5 GHz, -9 V] - [D, 1.5 GHz, +54 V]
 4. Subtract the Faraday Cup data from the chiral sample data. That is:
   
    [D, 1.5 GHz, -9 V] - [FD, 1.5 GHz, -9 V]
I will speak more about each of these methods in turn below.

# Chiral Difference method

