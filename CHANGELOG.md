# Milk: changes since first publication

*Changes to the report [Milk: one botnet, built under the names Guardian and Kestrel](README.md). The first version was published on 21 December 2026.*

**Second version, 21 December**

- The first version, published 21 December 2026, used the recording up to the early hours of 18 December, except for the builds and the address list, which it gave as of 16 December. The second version, the same day, extended it: about eleven days in place of nine, about 14,400 orders in place of 9,400, about 5,100 targets in place of 3,600, and 936 listed addresses in place of 780. The third version corrected the last figure to 951, as explained below.
- New in the second version: the rise in daily volume on 18 and 19 December; the shift in targeted
  ports from 18 December; the two-port agreement over the whole recording; a fresh message sample; and a
  check of 27 newer captures, none of which belongs to the family.
- Corrected: the scanning burst on 16 December was nine orders, not eight. "Most of both groups were
  already in the list on the first day" is now "about half". The two hosting groups are larger than first reported: 59 and 43 in the first version, 80 and 68 in the second, 80 and 70 from the third on, which counts the lists on both ports. The first counts were taken more narrowly, and one group has also grown.
- The first version's country list included two countries that ranked high only because of the two
  hosting groups. Those addresses are now counted with the groups, and the list is brought up to date.

**Third version, 22 December**

- New in the third version, of 22 December: the account of how I observed the server, the hashes of the four builds, and the corrections below.
- Corrected: the first two versions said that no build spreads until the server orders it, and cited a lab run. That was wrong. Every build has an SSH spreading routine, and in the 3 December build it runs at start-up with no order unless the build detects a virtual machine, as the earlier work cited at the top had already reported. The lab run was in a virtual machine, so it could not have shown spreading. The earlier versions also said the server "ordered scanning" on 16 December without saying that none of the four builds has the command used. The section *How the network gets new machines* is rewritten, and its old heading, "The listed machines do not recruit", is withdrawn.
- Dates: the first version's daily figures used eight full days, 10 to 17 December; its "as of 16 December" applied to the builds and the address list. This version's ten full days are 10 to 19 December.
- New: three orders on 13 December that point bots at a shell script, which the earlier versions did not report.
- Statements about what the server ordered are now limited to the two ports I watched. Builds are named by capture date where the 6 December build is not meant. The rise in volume on 18 and 19 December is no longer put down to the operator. The port 53 orders are described by method, not by what the targets run.
- The estimate of machines taking proxy sessions is now explained and given under one rule for both periods (about 46, then about 27). The second version quoted the first version's range beside a figure worked out differently.
- The second version's total of 936 listed addresses was the first port's list only, and it included three addresses of my own clients: two confirmed, and a third that very probably is. Across both ports, with those removed, the total is 951, and the overlap checks have been re-run on all of them. The first version's 780 also included the three.

**Fourth version, 22 December**

- Fourth version, 22 December: the earlier versions said the volume rose twice. The first "rise", from 10 to 11 December, was followed by a fall on 13 and 14 December and is day-to-day variation; only the rise on 18 and 19 December stands. The note on indicators now says that the cited note's file and service names carry the Kestrel build name and do not fit the Guardian builds, and reports what that note's detection rule matches among the four builds.
