### Problem Description

There were some initial concerns about hydrogen emission from the lead-acid batteries being used on the Segway robot. The first email detailing out concerns and options is listed first. At this point, we consulted Scott Sutcliffe (one of the CS Shop guys) who told us that there was no cause for concern.

### Piyush's Initial Email

**On Thu, May 23, 2013 at 3:05 PM, Piyush &lt;piyushk@gmail.com&gt; wrote:**

------------------------------------------------------------------------

Hi Liang and Peter,

A couple of weeks ago someone commented to Robert in the lab (I wasn't present) that we should not be charging lead acid batteries indoors due to release of Hydrogen. I have been looking into this issue for the past hour and a half and here is my status report. I don't have any expertise in the matter, and as such am not sure how trustworthy some of these sources are. I have also cced Ali and Sam, with whom I have had conversations about this yesterday and today.

Here is my current understanding of the problem

1.  Both charging (normal conditions) and overcharging (abnormal conditions) a flooded lead acid battery leads to the release of hydrogen and oxygen [1](http://www.battcon.com/PapersFinal2008/ODonnellPaper2008PROOF_6.pdf) (Pg 1 Sec 1). Hydrogen is not poisonous [2](http://www.ucc.ie/academic/chem/dolchem/html/elem001.html), but it is inflammable at a concentration of 4% to 94% (I believe this means 40k ppm to 940K PPM) [3](http://www.battcon.com/PapersFinal2008/ODonnellPaper2008PROOF_6.pdf) (Pg 8 Sec II)
2.  Under normal conditions, our battery chargers should not overcharge these batteries [4](http://www.amazon.com/Schumacher-SC-600A-SpeedCharge-Frequency-Battery/dp/B000H94F6E/ref=sr_1_2?ie=UTF8&qid=1369336143&sr=8-2&keywords=battery+charger) (See Product Description)
3.  We currently have this battery: Energizer Deep Cycle Marine Battery [5](http://www.energizer.com/batteries/vehicle-batteries/Pages/rv-batteries-sealed-lead-acid-batteries.aspx). I am not sure whether this is a gel battery or a flooded battery.

At this point, I would like to hear a bit more as to what Liang thinks. My understanding is that unless one of the battery chargers is malfunctioning, we should not be producing hydrogen gas in combustible quantities. Additionally, the room has some ventilation. We have run 3 months with the chargers being almost always on already, albeit unknowingly.

Here are possible options if action is required:

1.  Procure a hydrogen gas detector [6](http://www.sbsbattery.com/subpage_index.php?_subp_=109). I've looked up the cost at a vendor, and it's approximately $1000. Figure out if we are above 2% hydrogen by volume and take action as necessary.
2.  Replace the batteriy:
    -   Here is the battery I have in mind. This still fits in our battery box, and is roughly the same weight [7](http://www.optimabatteries.com/us/en/shop/bluetop/bluetop-group-31-dual-purpose-deep-cycle-and-starting/).
    -   It is an AGM style battery. From this reference, even under adverse overcharging conditions it will produce far below the 4% hydrogen emission required for combustion \[6\]. This suggests that multiple battery chargers will have to fail simultaneously for this problem to arise.
    -   Cost is $300 for 1 battery, or $1500 for 5 robots (In contrast, our current batteries are &lt; $100). This is comparable to the cost of replacing the segway batteries themselves ($400 per 1 battery), but provides power for much longer since the laptops cannot stay operational on their own batteries for more than 2-3 hours under computational load.
    -   We will lose some capacity
        -   Current batteries are 125Ah with a reserve capacity of 210 minutes
        -   Optima batteries are 75Ah with a reserve capacity of 155 mintues
        -   We have measured our power draw in the past to be about 100W. With a 75Ah battery, this gives us a theoretical maximum of 9 Hours. Assuming 2/3rd efficiency, this still gives us about 6 hours without digging into the reserve capacity.
    -   These batteries have additional benefits [8](http://www.solar-electric.com/deep-cycle-battery-faq.html#AGM).

I would like to hear what you all of you think.

Thanks!

Piyush

### Scott's Reply

**On Fri, May 24, 2013 at 3:55 PM, Scott Andrew Sutcliffe &lt;spot@cs.utexas.edu&gt; wrote:**

------------------------------------------------------------------------

I had a look and they are lead acid. The highest amperage they'll be charged at is 6 amps so there is no real hazard. Just to be safe, I gave them the ABC Extinguisher out of the shop.

------------------------------------------------------------------------
