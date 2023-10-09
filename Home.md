# Life Table statistical methods for disk failure times.

### tl;dr

Life table statistical methods offer a probabilistic framework for understanding times to failure in hard drive and solid state drive performance records published by a commercial cloud storage vendor.

### Background

Backblaze drive storage failure data have been [published quarterly](https://www.backblaze.com/blog/10-stories-from-10-years-of-drive-stats-data/) for more than 10 years, providing objective data about hard disk (HD) and solid state drive (SSD) reliability under sustained load in a commercial setting. Regular blog posts provide opinions based on descriptive measures such as annualised failure rates, but no statistical evidence or hypothesis testing has been used to support any of the conclusions. 

#### Statistical challenges

The core problem is that drive failures are relatively rare events, so _most observations are incomplete_ at analysis. The daily status of hundreds of thousands of drive units is automatically monitored, with failures being counted each day, and published every quarter. Only a small minority of drive units under observation will fail during each period. In practice, the failure data is _censored_ at the time of analysis for all the drives remaining in service. If no new drive units were added to the existing pool, it would still take decades of patient observation, before they all eventually failed.

Specifically, this is _right censored data_, because the _future failure times_ of all of the non-failed drives remain unknown, at the time data is analysed. Most conventional statistical models become unreliable when there are substantial proportions of incomplete or missing data. Fortunately, methods have been developed to reliably analyse this type of failure time data.

The _right censored_ drives still in service at the end of the observation period have not failed, but they contribute information as the denominator for failure rate estimates. Information from failed and from surviving drives can be combined to estimate instantaneous failure rates reliably, at each point in time when an individual drive fails and is removed from further observation. The uncertainty surrounding these instantaneous rate estimates can be estimated, allowing hypotheses about different groups of drives to be tested reliably, if appropriate mathematical methods are used. Each individual drive's _service start date_ is available when a unique drive identifier first appears in the data stream over time, so there is no _left censoring_ of this data. Well understood failure time models such as the non-parametric Kaplan Meier model, or the Cox Proportional Hazards model, are applicable.

### Life table methods 

Each drive's first date of service in the raw data is noted. When a unit fails, the failure and the date are noted, or if a unit has not failed, the number of days between first appearance and last observation date are noted. A _life table_ is created, with the total number of drive-days of observation, and the instantaneous failure rate. Each row in this table represents a day when one or more individual drives fail and are permanently removed from further onservation. On days without any failures, the table does not change so no new row is added. 

After failing, a drive contributes no additional information. The life table remains unchanged on days when no failures are recorded. Statistical methods based on life tables have a wide range of applications, including optimising engineering methods to make components more long lasting, or comparing the effects of treatments on cancer patient survival. 
