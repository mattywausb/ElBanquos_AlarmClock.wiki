RDS deliveres the timestamp not in a coninuous stream but mostly in little peaces.

At least the RDS Module and library I am using is not very good in detecting bad transmissions.
Therefore I get a lot of time stamps, that are wrong, due to disturbances in the signal.

(Tankfully I was using a station with a weak signal, so I already got this problmen in prototype development).

To Build a alarm clock, that will keep track of time by using RDS I implemented a procedure, that will take a long time to find the first valid time but hopefully will filter out all the rubbish. It works as follows:

For the timestamp we just have as reference, I define a trust score with four zones: "NO TRUST", "CANDICATE", "ACCEPTABLE", "GOOD"

1. only accept new time telegrams after a time gap (RDS Cooldown time) so we dont collect repetetive data from the same burst
2. Compare new telegram with the time, calculated from the actual reference
- If it is within a defined tolerance of some minutes, use the telegram as new reference and increase trust by 1
- If it is out of the tolerance action depends on the trust zone:
  - NO TRUST: set trust to 0 and use new telegram as reference (switch to new telegram)
  - CANDIDATE or better: decrease trust by 2 but keep current reference (reject new telegram)

The clock uses the time only when the trust is at least ACCEPTABLE. When the trust is GOOD, the clock stops scanning for information in short intervals.

This procedure may take a long time to get the valid time , but normally it will only be necessary during startup and change of sunlight saving time.

Example: When the station sends a time telegram every minute without any disturbance, it will take 10 Minutes to reach ACCEPTABLE trust.

This can be enhanced by tracking multiple values. (Not implemented yet)

Another approach will be to switch to other stations after a number of unsuccesfull attemps.