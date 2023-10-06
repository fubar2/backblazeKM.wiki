# Life Table statistical methods for disk failure times.

This repository demonstrates the use of specialised life table statistical methods as a probabilistic framework, for describing and understanding times to failure, in a large, public collection of hard and solid state drive failures over time.

### Background

#### Data origins

Backblaze storage failure data have been [published quarterly](https://www.backblaze.com/blog/10-stories-from-10-years-of-drive-stats-data/) for more than 10 years, providing objective data about hard disk (HD) and solid state drive (SSD) reliability under sustained load in a commercial setting. Regular blog posts provide opinions based on descriptive measures such as annualised failure rates, but no statistical evidence or hypothesis testing is used to support any of the conclusions. 

#### Statistical challenges

Like many situations, the core statistical problem is to deal appropriately with incomplete information. Drive failures over time are relatively rare events. These are counted and published every quarter, but only a tiny minority of drive units under observation will fail during each period. As a result, this failure data is _censored_ at the time of analysis. Otherwise it may take many years of observation without adding any new units, before they all eventually fail. Specifically, this is _right censored data_, because the _future failure times_ of all of the non-failed drives remain unknown, at the time data is analysed. 

The _right censored_ drives still in service at the end of the observation period have not failed. They contribute information, providing the denominator for failure rate estimates. The combined information from failed and from surviving drives can be used to estimate instantaneous failure rates reliably, each time an individual drive fails and is removed from further observation. 

Hypotheses about different groups of drives can be tested with specialised methods such as the well known Kaplan-Meier statistics. Note that there is no _left censoring_ in this data because every individual drive's service start date is available from the first date each unique drive identifier appears in the data stream over time.
 

Each drive's first date of service in the raw data is noted. When a unit fails, the failure and the date are noted, or if a unit has not failed, the number of days between first appearance and last observation date are noted. A _life table_ can be created to show the total number of drive-days of observation, and the instantaneous failure rate, each time an individual drive fails and is permanently removed. 

After failing, a drive contributes no additional information. On days when no failures occur, the life table does not change, so there is no need for updating. Statistical methods based on these life tables have a wide range of applications, such as in optimising manufacturing methods to make longer lasting components, or studying the impacts of different kinds of treatment on survival in human cancer patients. 
