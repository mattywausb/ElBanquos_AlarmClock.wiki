RDS deliveres the timestamp not in a continuous stream but mostly just in a short burst, every minute.
Even though RDS includes Parity bits to check and correct for transmission errors at least the RDS Module and library I am using is not very good in detecting bad transmissions.
Therefore I get a lot of time stamps, that are wrong, due to disturbances in the signal.

(Thankfully I was using a station with a weak signal, so I already got this problmen in prototype development).

To build an alarm clock, that will keep track of time by only using RDS I implemented a procedure, that will evaluate the captured time value very carefully, before applying it to the clock. It works as follows:

Distinguish between
* the current clock time (Initially will be -1)
* the actual candidate time  (Initially will be -1)
* the last received RDS time

For the candidate time and the clock time I keep track of a trust value (starting with 0=none and going to 20=best) and the timestamp of the last synchronization with the rds (0=none). For the current radio station there is also a failure counter starting with 0

When I receive a rds time signal the following rules will be applied

* Without any candidate, use it as candidate
* with a candidate check the rds time it against calculated time progress of the candidate. 
    * If the rds time is correct within 10 seconds, synchronize the candidtate and increase the trust to the candidate.
    * if the derivation is too high 
        * increase the failure counter of the radio station
        * If  we dont have a minimum trust to the candidate, throw away the candidate and take RDS as new start point. Increase Failure counter of the stations
        * With a miminmum trust ignore the RDS time but decrease the trust in the candidate
* if the time since the last RDS Time is to long, increase the failure counter of the station
* As soon as the trust to the candidate reaches a minimum threshold there is no clock time at all: copy candidate  and trust from the candidate to the clock values
* keep on measuring, and always, when the trust in the candidate is equal or higher then the clock, copy the candidate to the clock.
* sould the trust into the candidate decfrease, the system stick to the last clock value it trusted
* should the failure counter for the radio reach a theshold, the system changes the channel.