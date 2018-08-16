RDS deliveres the timestamp not in a continuous stream but mostly just in a short burst, every minute.
Even though RDS includes Parity bits to check and correct for transmission errors at least the RDS Module and library I am using is not very good in detecting bad transmissions.
Therefore I get a lot of time stamps, that are wrong, due to disturbances in the signal.

(Thankfully I was using a station with a weak signal, so I already got this problmen in prototype development).

To build an alarm clock, that will keep track of time by only using RDS I implemented a procedure, that will evaluate the captured time value very carefully, before applying it to the clock. It works as follows:

Distinguish between
* the current clock time (Initially will be -1)
* a candidate time  (Initially will be -1)
* the last received RDS time

For the candidate time and the clock time I keep track of a trust value (starting with 0=none and going to 20=best) and the timestamp of the last synchronization with the rds (0=none). For the current radio station there is also a trust value starting with 10

When I receive a rds time signal the following rules will be applied

* Ensure, this RDS message is at least 10 seconds after the previous (dont evaluate every burst) 
* Without any candidate, use the received time it as candidate
* with a candidate check the rds time against the calculated time progress of the candidate. 
    * If the rds time is correct within 10 seconds, synchronize the candidtate and increase the trust to the candidate (capped at 20) and radio station (capped at 10)
    * if the derivation is too high 
        * decrease the trust of the radio station
        * If  we dont have a minimum trust to the candidate, throw away the candidate and take the RDS as new candidate. Increase Failure counter of the stations 
        * With a miminmum trust to the candidate ignore the RDS time but decrease the trust in the candidate
* if the time since the last RDS Time is to long ago, decrease the trust of the station
* As soon as the trust to the candidate reaches a minimum threshold check the trust into the current clock. If the trust into the candidate is equal or higher then the clock, take the candidate as new clock value
* should the trust for the radio station reach 0, the system changes the channel but keeps the candidate

The following thresholds seem good engough
Acceptable candidate: Trust of 10 (will take at least 10 minutes in the initialization until the first time is set)
