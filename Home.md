Welcome to the TreeSearch wiki!  

This wiki will describe some of the key functions of the TreeSearch library. It is currently under completion.  


GEM clustering algorithm (found in GEMPlane.cxx, function GEMDecode):  

1. Step 1: Strip selection;  
For each plane are selected strips which are part of this plane. 
These strips are checked not to be duplicates of other strips.
Then the strips deconvolution (the calculation of the strip amplitude from the three first ADC samples) is done. During this step, the pulse shape is also checked. The hit is flagged as "good" if 0<=ADC[0]<ADC[1]<ADC[2]. 
The strips are rejected if the sum of the three first samples is zero. 
All remaining strips after this rejection step are selected for clustering, unless the "check pulse shape"" flag is activated in the database, in which case only the strips which have been flagged as "good" during the deconvolution are selected.  
Between the strip selection and the clustering, the strips are sorted by increasing channel number. This step is mandatory for a correct clustering.  

2. Step 2: Cluster size determination;  
By default, every suite of consecutive strips is considered as one cluster. However, in the case this consecutive suite of strips is too large (i.e. larger than the value set by the "maxclustsiz" flag in the database), one may want to check if this cluster has a double structure, or if, in other words, it could be split in two.
To do so, a maximum of the ADC value is searched for. If this maximum (with ADC value "Max") is found and one of the following strips as an adc value less than Max*(1-splitfrac) (where the value of "splitfrac" is determined in the database), then a local ADC minimum is looked for. If this minimum (with ADC value "Min") is found and one of the following strips has an adc value over Min*(1+splitfrac), then the cluster is split in two at the minimum. The first cluster (before the minimum) is kept as it is; the splitting algorithm is then applied to the second one.
If any of the splitting steps is unsuccessful, the cluster is kept intact. 
From the outcome of this step is determined the hit "type". This type is 0 if the hit was not larger than the maximal size in the first place. If a maximum not followed by any lower ADC strip is found, the hit is type 1. If the maximum is followed by a lower ADC strips, but no local minimum may be found (i.e. followed by higher ADC strips), the hit is type 2. If a hit is split, the hit before the minimum is type 3. The type of hit(s) after the minimum depend of the outcome of the hit splitting procedure.

3. Step 3: Cluster position and time calculation;  
After we have defined the size of a hit, we compute its position, its time, and its ADC sum. 
The position is the sum of the strips positions weighted by their ADC value, divided by the ADC sum. 
If the algorithm is processing Monte Carlo, the hit MC time is also determined, as the time of the earliest strip. The MC position is also calculated, as the mean MC position of the strips. 
If the hit contains a "primary strip" (i.e., due to a primary particle), the time and position are calculated as the time and position of this primary strip. 
At the end, the hit information stored is the following:
position, time, ADC sum, size, type, and resolution.
If the algorithm is processing Monte Carlo, the following information is also stored:
MC track (>0 if primary, 0 otherwise), MC position, MC time, Number of background hits (highest number of hits overlapping for each strip of the cluster).

