# 4 Possible Methods
The asymmetry data which we collected has an instrumental asymmetry associated with it that varies from day-to-day as can be seen in the image below.
![allEligibleAssymetries](https://user-images.githubusercontent.com/6043860/153934447-f5506cf1-bcbc-4ed4-be22-aaac50858a3e.png)
Look, for example, at the measurements immediately before and after the "12-15" line. 
An even more extreme example is seen on the points on either side of the "01-20" line.
The true asymmetry we are trying to measure won't change value from day to day like that, so we need a way to remove this instrumental asymmetry from our measurement.

When I collected the above data I also collected data with the laser detuned and the target positively biased. We expect these configurations to give us zero asymmetry, so we should be able to subtract these from the signal measurements to remove the instrumental asymmetry. The issue is that we collected so many different kinds of background that there are many ways to accomplish this.

I see four different ways in which we could proceed.
 1. Take the "chiral difference." That is, calculate: 
    
    [D, 1.5 GHz, -9 V] - [L, 1.5 GHz, -9 V]

    This is the method that I have used in any data I have presented thus far.
 2. Subtract the Off-Resonance data from the On-Resonance data. That is:

    [D, 1.5 GHz, -9 V] - [D, 12 GHz, -9 V]
 3. Subtract the positive bias data from the negative bias data. That is:
 
    [D, 1.5 GHz, -9 V] - [D, 1.5 GHz, +54 V]
 4. Subtract the Faraday Cup data from the chiral sample data. That is:
   
    [D, 1.5 GHz, -9 V] - [FD, 1.5 GHz, -9 V]
I will speak more about each of these methods in turn below. 
I also want to note that each of these method will eventually incorporate normalizing to electron polarization in some way, but for now, we are ignoring the exact way in which that will occur. 

## Chiral Difference method

[D, 1.5 GHz, -9 V] - [L, 1.5 GHz, -9 V]

This is the method which I have primarily been using when I have been displaying "Run Summary Data" such as shown below.

<img src="https://user-images.githubusercontent.com/6043860/153938142-17acac78-3a46-4a01-8e38-7b00754b64a9.png" width="300">

The primary advantage of this method is that the bias and the pump laser detuning are the same for each measurement. 
The only difference is the sample on which we are measuring the asymmetry.
Where this method runs into difficulty is if the instrumental asymmetries are associated with the differences in the deposition of the chiral molecules.
Because our D- and L- samples could have varying thicknesses of cysteine, this could result in a false asymmetry.
The image below, though blurry, reveals how there can be a visible difference between the two pins which I performed measurements on.
 
<img src="https://user-images.githubusercontent.com/6043860/153939465-8c5b86fe-abc0-4e73-9e09-13762be1e1fa.jpg" width="200">

Note that white patches are clearly visible on the left pin, but are far less apparent on the right image. And not just because the image is more blurry on the right. 
I could show [a video](https://photos.app.goo.gl/TsFqdU1qWJi5z4z29) that would make this apparent.

My technique for addressing this issue on these data is to collect many measurements and average them.
In the future, it could be more properly addressed by using a different deposition method that is more reproducible.
We could also choose to collect more data to speak to the possible magnitude of this issue by putting some of the pins on which we conducted our measurements on into the XPS machine and measure the concentration of sulfur on a few of the pins to see how much it varies.


## On-Resonance Subtract Off-Resonance

[D, 1.5 GHz, -9 V] - [D, 12 GHz, -9 V]

This choice seems attractive after considering the chiral difference method because we don't have the same issue of a possibly different thickness of the layer of cysteine.
The problem with this method is that we can readily observe an instrumental effect related to the detuning, and subtracting the off resonance data from the on-resonance data would seem to contribute more to an offset in our asymmetry measurement rather than reducing it. 
Consider the data below, where the points are grouped by the frequency of the pump laser.

<img src="https://user-images.githubusercontent.com/6043860/153945779-32511df4-e056-41a4-bc93-f42ab2df6a53.png" width='300'>

Note that the 12 GHz data is at a very different asymmetry than the 1.5 GHz data.
In this case, the 12 GHz data is much larger in magnitude, but other datasets have been collected where the off 1.5 GHz data has a higher asymmetry value than the 12 GHz data.

Another drawback of this method is that at 12GHz, the electrons are not fully depolarized, so we aren't subtracting zero polarization, but more accurately something 1/10 the magnitude of the on resonance polarization.

## Negative Bias Subtract Positive Bias

[D, 1.5 GHz, -9 V] - [D, 1.5 GHz, +54 V]

This method has a certain draw in light of the 12 GHz data not having zero polarization. 
By subtracting the background this way, we would then have two data points we could use to try to observe an asymmetry.
One at a high electron polarization and another at a low electron polarization. 
A drawback is that the pin being biased to different potentials means that the electron beam path would be modified and the beam could be incident on different spots on the chiral target.
Additionally, we can't be sure that we won't observe an asymmetry with a positive bias, though our best understanding of the physics of the situation indicates that this is the case.

## Chiral Target Minus Faraday Cup

[D, 1.5 GHz, -9 V] - [FD, 1.5 GHz, -9 V]

This method gives us the most flexibility, because we can investigate subtracting the Faraday cup from any combination of the pump laser detuning and target bias. We assumed that we wouldn't observe an asymmetry when we had a positive bias on the sample, but whether or not that is true could be determined by subtracting the Faraday cup asymmetry because there is no chiral molecule to influence the measurement on that detector. 

# Concluding thoughts
The Chiral Target Minus Faraday Cup seems like the best method to apply to our analysis. 
The faraday cup asymmetry value follows the asymmetries that are measured on the chiral targets, despite it not having any chiral molecules deposited on it. 
It should therefore remove a sizeable portion of the instrumental asymmetries that exist in the system, without worry of any residual polarization or energetic secondary electrons escaping the +54 V bias.
Finally, after subtracting the faraday cup asymmetry, the difference between the detectors should be taken, as this should remove any additional instrumental asymmetries that could remain and roughly double the signal if it exists. 

As an alternative, I think it would be a reasonable approach to use our datasets which we've decided are not the optimal configuration as a trial bed. 
Here we can search for correlations between the instrumental asymmetries (tuned vs. detuned) and the overall drift from day to day.

Finally, we need to decide what is the best method for determining the error associated with the aggregate of all of this data. Based on the variation in the raw asymmetry from day to day, I think we don't have a good understanding of the source of our errors, so we should implement a method in which we use the scatter in our datapoints to determine the size of the error bar.