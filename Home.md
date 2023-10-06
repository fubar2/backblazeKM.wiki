# Life Table statistical methods for storage failure times.

### Background

#### Data origins

Backblaze storage failure data have been [published quarterly](https://www.backblaze.com/blog/10-stories-from-10-years-of-drive-stats-data/) for more than 10 years, providing objective data about hard disk (HD) and solid state drive (SSD) reliability under sustained load in a commercial setting. Although there are regular blog posts providing opinions based on descriptive measures such as annualised failure rates, no statistical evidence or hypothesis testing has been provided to support any of the conclusions. The purpose of this repository is to show how well established life table statistical methods can provide a probabilistic framework for understanding the failure times and for testing hypotheses. 

#### Statistical issues

The central statistical challenge is to deal appropriately with incomplete information. Data are collated periodically, long before every drive under observation has failed, so the data is described as being _censored_. Specifically, this is _right censored data_, because the _future failure times_ of all of the non-failed drives remain unknown, at the time data is collated and published. 

The _right censored_ drives have not failed, but they do contribute useful information, providing the denominator for failure rates during the observed service period. The combined information from failured and right censored drives must be treated in a mathematical way, to estimate failure rates in a reliable statistical way. Hypotheses about different groups of drives can be tested with specialised statistical methods such as the well known Kaplan-Meier statistics. Note that there is no _left censoring_ in this data because every individual drive's service start date is available from the first date each unique drive identifier appears in the data stream over time.
 

Each drive's first date of service is readily available, and when a unit fails, the date is also available. At the end of each quarter, most drives remain in service, since failure rates are relatively low. 
Life table statistical methods used widely in engineering and population health are 
