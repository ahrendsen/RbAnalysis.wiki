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
I also want to note that each of these method will eventually incorporate normalizing to electron polarization in some way, but for now, we are ignoring the exact way in which that will occur. 

# Chiral Difference method
This is the method which I have primarily been using when I have been displaying "Run Summary Data" such as shown below.
![2022-01-19_chiralAsym_NoNormalization_average_lastTwoRemoved](https://user-images.githubusercontent.com/6043860/153938142-17acac78-3a46-4a01-8e38-7b00754b64a9.png)

The primary advantage of this method is that the bias and the pump laser detuning are the same for each measurement. 
The only difference is the sample on which we are measuring the asymmetry.
Where this method runs into difficulty is if the instrumental asymmetries are associated with the differences in the deposition of the chiral molecules.
Because our D- and L- samples could have varying thicknesses of cysteine, this could result in a false asymmetry.
The image below, though blurry, still reveals how there can be a visible difference between the two pins which I performed measurements on. 
![IMG_20220126_203859266-COLLAGE](https://user-images.githubusercontent.com/6043860/153939465-8c5b86fe-abc0-4e73-9e09-13762be1e1fa.jpg)
Note that white patches are clearly visible on the left pin, but are far less apparent on the right image.

Unfortunately, my technique for addressing this issue on these data is to collect many measurements and average them.
In the future, it could be more properly addressed by using a different deposition method that is more reproducible.
We could also choose to collect more data to speak to the possible magnitude of this issue by putting some of the pins on which we conducted our measurements on into the XPS machine and measure the concentration of sulfur on a few of the pins to see how much it varies.


# On-Resonance Subtract Off-Resonance


