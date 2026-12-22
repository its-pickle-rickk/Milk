# Milk: one botnet, built under the names Guardian and Kestrel

*Phoenix A honeypot project · all dates UTC*

**In short.** Guardian and Kestrel are not two botnets. They are names compiled into different builds
of one program, whose operator calls the code Milk.

- **One operator.** I assess with high confidence that one operator or group runs all of it from one control server.
- **One stream of orders.** I watched two ports on that server; it sends the same attack orders to both, within a second of each other.
- **What it orders.** Over about eleven days in December 2026 it sent about 14,400 attack orders against about 5,100 targets: mostly one-minute floods, in the pattern of a DDoS-for-hire service.
- **The address list.** It also sent every bot a list of about 950 addresses in a message the protocol labels as a list of peers. What that list means is not established: it is not a count of working bots. Of ten listed addresses I looked up, four are home devices
that look like victims; the status of the other six is not established.
- **Spreading.** The 3 December build spreads by itself over SSH, using a victim's own keys, and the other three carry the same routine; neither my sensors nor the server's orders would show that.

**Earlier work.** One of the four builds, the Kestrel build of 3 December, was taken apart in public on
the day it appeared: "Reverse Engineering Kestrel: A Linux Proxy and DDoS Bot That Hides Its C2 Behind
ChaCha20 and STUN", by the GitHub user debugactiveprocess, published 3 December 2026
(https://github.com/debugactiveprocess/notes). That note covers the one build in more detail than this
report does, and its indicators are there. This report adds the other three builds, the evidence that
one operator is behind all four, and a view of the operation at work over eleven days.

**Where the figures come from.** The builds were captured by my honeypots. The figures on orders, the
address list and proxy sessions come from watching what the control server sends to its bots. I took part in no attack and relayed no traffic. *How I observed the server*, near the end, says exactly what was done.

## One operator, four builds

My honeypots captured four builds of this program in nine days.

| Captured | Name compiled into the build | Architecture | Compiler |
|---|---|---|---|
| 28 November | guardian | x86-64 | GCC 4.1.2 |
| 30 November | guardian | ARM | GCC 4.2.1 |
| 3 December | kestrel | x86-64 | clang |
| 6 December | kestrel | x86-64 | not identified |

The name is a default that the build uses for its files and for the tag it reports to the server; the
command that starts the bot can override the tag. It is a label on a build, not a separate bot. No build
carries "milk" as its name. That word is the operator's: it is in the path three of the four builds were
compiled from and in the name of a service that every build installs.

**Why one operator.** The builds come from at least two different toolchains: the two November builds from an old GCC cross-compiler kit (4.1.2 for x86-64 and 4.2.1 for ARM usually ship together), the 3 December build from clang. Yet they share settings byte for byte. Two of those carry the argument, because they are choices a separate operator would change:

- All four plant the same login key on infected machines, so that its holder can get back in.
- The 28 November, 30 November and 3 December builds are set to connect to the same control server on the same port. The 6 December build connects to the same server.

Three more are shared but weigh less, since anyone building from the same source would inherit them:

- All four use the same key to encrypt their configuration.
- All four embed the same fixed list of proxies: 1,569 address-and-port entries on 987 different IP addresses.
- The two December builds share an unusual constant in the cipher that protects their traffic. For the Guardian builds this is inferred from their identical configuration, not read out separately.

The 28 November and 3 December builds, both x86-64, have the same configuration, entry for entry, except for the name the bot gives itself. The 3 December build still uses "guardian" for its internal lock names.

Someone who bought or copied the program would point it at their own server and would not hand every
machine they infect to another person's login key. I assess with high confidence that one operator or
group controls all four builds. I do not know who. One party running the server on behalf of several
customers is not excluded.

**What differs between the builds.**

- The 28 and 30 November builds have housekeeping the 3 December build lacks: a scanner that looks
  through running processes for rival malware, 51 fixed file paths of rivals to delete, and three extra
  ways to survive a reboot. This comparison is from text in the files, not from reading the code.
- The 6 December build is a large step up: exploits for home routers and similar devices, container
  escapes, and collection of cloud credentials from the metadata service of the machine it runs on.

All four share the core: flood attacks, a SOCKS5 proxy with a small web control page, spreading over SSH, theft of cloud credentials from files and environment variables, and a list of 157 rival malware names to kill. All four also have commands to start a cryptocurrency miner, open a remote shell, and download and run a script, as the earlier work found for the 3 December build. For the two December builds these are read from the command handler; for the November builds, from the command names in the file. 

The order above is the order of capture, not proof of the order of writing.

**Nothing newer has been found.** As of 16 December, the newest capture that belongs to the family is
the 6 December build. Of the 39 files captured after it, 37 were examined and do not match. The other
two could not be unpacked; how they arrived and what they were built for mark them as a different
family, Mozi. Of 27 further files captured up to 21 December, none matches: 20 were examined in full, and 7 larger ones were checked for the login key every build of this family plants. One of the seven was compressed and was unpacked before the check. The network was still handing out attack orders two weeks after the newest build was captured.

**Detection.** A YARA rule anchored on the shared secrets and on text from the proxy control page
matches all four builds and nothing else among the 144 different files my honeypots had captured. The
6 December build is compressed and matches only after unpacking. The rule is not published with this
report.

## One stream of orders, two ports

I watched two ports on the control server. The earlier work cited above lists further ports that the 3 December build falls back to, and a second command channel dressed as STUN traffic; I watched neither, so every statement here about what the server ordered is about these two ports. The 28 November, 30 November and 3 December builds use the first by default. The installer for the 6 December build points it at the second. Both ports carry the same
protocol and the same commands.

Attack orders are broadcast: every bot connected to a port gets the same orders. Only proxy sessions and
proxy account settings are sent to bots one at a time. And the two ports get the same orders.

Over about four days when both ports were recorded without a break, the server sent 4,153 attack
orders. An order here is one broadcast: the same method, target, duration and port, with copies arriving
within ten seconds counted once.

| Orders, of 4,153 | Count | Share |
|---|---|---|
| Seen on both ports | 3,892 | 93.7% |
| Seen on the second port only | 143 | 3.4% |
| Seen on the first port only | 118 | 2.8% |

Of the orders seen on both ports, the two copies arrived within one second of each other in 99.6% of
cases, typically under a tenth of a second apart.

The targets agree as well: 1,746 different targets on the second port and 1,733 on the first, with 39
(2.2%) seen only on the second and 26 (1.5%) only on the first. Two recordings of the same port differ
from each other by 3 to 5%, so the one-port-only orders are gaps in the recording, not separate tasking.

Over the whole recording the picture is the same: of about 14,400 orders, 90.8% were seen on both ports, and the two copies arrived within one second of each other in 99.8% of cases. More orders were seen on the second port only in the later days (7.1% over the whole span). I read that as thinner recording of the first port, not separate tasking, but I have not established it.

This is one operator sending one stream of orders through two doors. It is the same conclusion the builds give, reached from the server's own traffic.

Most of what the server sends is not attack orders. In a random sample of 1,200 messages from the second port, taken over the whole recording, 78% were housekeeping (address lists, relayed notices, server lists), 10.5% were proxy sessions and proxy account settings, and 11% were attack orders.

## What the bots are told to do

These figures cover about eleven days in December and both ports. They count orders, not attacks carried
out.

**About 14,400 attack orders against about 5,100 targets.** The order count uses the ten-second rule
given above. The server often repeats an identical order a minute or a few minutes later; counting everything within five minutes as one order gives about 10,000.

Of the 14,446 orders, 13,124 named an IP address, 1,253 a hostname or web address, and 69 a block of addresses. Between them they named 5,076 different targets: 4,494 addresses, 531 hostnames and 51 blocks.

**From about 600 orders a day to about 2,600.** Orders on each of the ten full days recorded:

| 10 Dec | 11 Dec | 12 Dec | 13 Dec | 14 Dec | 15 Dec | 16 Dec | 17 Dec | 18 Dec | 19 Dec |
|---|---|---|---|---|---|---|---|---|---|
| 601 | 1,157 | 1,302 | 633 | 868 | 1,574 | 1,257 | 1,295 | 1,971 | 2,580 |

Daily volume moved between about 600 and about 1,570 through 17 December, with no steady trend: it about doubled from 10 to 11 December and fell back on 13 and 14 December. Then it rose to about 2,000 on 18 December and about 2,600 on 19 December, the busiest day recorded.

That rise shows on the second port, which one client recorded for the whole period, so it is a change in what the server sent and not an effect of how I recorded. Whether the operator or customer demand drove it, I cannot tell, and two days are too few to call it a new level.

**Around the clock.** Orders are most frequent from 12:00 to 21:00 UTC and least frequent around 08:00
UTC. The longest pause was 2.6 hours, during which the server kept sending other messages. The hourly
shape does not locate the operator or the customers.

**Short attacks.** 56.5% of orders ask for 60 seconds, 17.6% for 120 seconds, 17.3% for 100 seconds and 3.9% for 30 seconds. Almost nothing runs longer than a few minutes.

**Mostly plain floods.** The orders used 35 method names.

| Method | Orders | Share |
|---|---|---|
| udp | 6,956 | 48.2% |
| pps | 3,381 | 23.4% |
| udmux | 1,064 | 7.4% |
| tls | 737 | 5.1% |
| discord | 609 | 4.2% |
| ack | 346 | 2.4% |
| https | 326 | 2.3% |
| 28 other names | 1,027 | 7.1% |

Going by the method names, network floods are 84% of orders, website attacks 9.5%, methods named for a game or chat service 6%, and amplification under 1%. These are counts of orders the server issued,
not of attacks carried out.

The 3 December build's command handler recognises 38 method names, read from its code one comparison at
a time, and the other three builds contain the same names. Thirty-four of the 35 names the server
ordered are among them. The one that is not, `conn`, was ordered twice and never again. It may be a slip by whoever typed the order, or a method in a build I do not hold; I cannot tell. No method name first appeared after 16 December.

**What is aimed at.** 23% of orders go to port 80, 18% to port 53 and 9.5% to port 443. These labels come from default port numbers; I probed no target.

- **Port 53.** The port number does not show what the target runs: port 53 is a common choice for flooding any machine, and almost none of the orders to it are amplification. Of the 2,630 orders to port 53, 97% used three flood methods (udp, udmux, pps), and the methods named for DNS, amplification included, made up about 1%.
- **Games.** About 13.5% go to the default ports of game services: Xbox Live and Call of Duty (6.1%), GTA Online (2.8%), Minecraft (1.5%), FiveM (1.2%) and others.
- **A shift from 18 December.** The mix shifted from 18 December. Port 2000, almost unused before, took 12% of orders from then on, and port 161, the default of SNMP, took 4%; I have not identified the service aimed at on port 2000. It is a common default on network equipment (MikroTik's bandwidth test, Cisco's phone signalling), and its rise beside SNMP may mean network gear is being aimed at; that reading rests on the port number alone and is a lead, not a finding. The rise is also narrow: 632 orders against 12 targets, all plain floods, which a few customers returning to a handful of hosts would produce. Orders to the default port of IPsec VPN gateways, 1.5% until then, stopped.

**Who is aimed at, by network.** I looked up the network of each target address in a public routing
table held on my own machine, so that no target address was disclosed to anyone. Going by network names,
about 40% of the address targets sit in hosting, cloud and content-delivery networks and about 60% in
consumer and business internet providers. The largest single networks are Cloudflare (13%, which means websites behind it) and Amazon (11%), followed by Google Cloud, Orange Polska, OVH and Comcast.

By the country where the network is registered, which is not always where the machine is, 51% are in the United States, 14% in Poland, about 4% each in France and the United Kingdom, and under 3% in Germany. The Polish share is
mostly home internet providers.

This looks like the order book of a booter service: many short attacks on what look like game servers, websites and home connections. I have no direct evidence of customers; the pattern is what suggests them.

**Most targets are hit once.** 66% of targets appear in one order, 26.5% in two to five, 6% in six to twenty, and 1.4% in more than twenty. The longest-running case spans the whole recording, eleven days from first order to last.

No new method name appeared in the orders during the period, apart from that one.

**Other orders.** The builds have commands to mine and to open a remote shell; on the two ports I watched, the server sent neither. On 13 December it sent three orders, within about fifteen minutes, that point bots at a shell script on a web server. The earlier work cited at the top describes that command as download-and-run. I did not retrieve the scripts, so what they do is not known.

I do not publish targets. A target is someone being attacked.

## The proxy side

Every build runs a SOCKS5 proxy with user accounts and a web control page, and the server sends account
lists and proxy sessions to individual bots. The program is built to offer proxy access through
infected machines. Who uses it is not established.

The server numbers its proxy sessions and hands each connected machine a share of them. Dividing the full range of numbers issued by the share my own connections were handed, and leaving my own connections out, estimates how many machines were taking proxy sessions: about 46 up to 16 December, and about 27 over the last four days recorded.

It is a rough figure. Taken from one of my connections at a time it ranges from about 28 to about 105 for the first period, which is why the first version of this report gave a range of 46 to 87. The fall to 27 may mean fewer machines, or only that sessions were shared out unevenly. This is the
only count of machines, as opposed to addresses, that the data gives, and these machines were connected
to the server at the time.

The 1,569 proxy entries built into every build are a different thing. They are other people's proxies
that the program connects out to: no login, three proxy protocols, about a quarter of them in one
network. The 3 December build sends its HTTP/2 website flood through them, so that the
attack reaches the target from the proxy's address and not the bot's. The proxy service above does not
use them: it relays a customer's traffic straight from the infected machine. Who owns those machines is not established, and I do not
publish them.

## The address list

**About 950 advertised addresses.** The control server regularly sends each bot a list of addresses
that it presents as other members of the network. Across the recording those lists named 951 different IP addresses, not counting my own clients: 933 on the first port and 697 on the second, with 679 on both. The end of each list was not always readable, so the full advertised set is larger.

The protocol labels this message as a list of peers, and each entry is an address with a port, which is why I read it as the server presenting members of the network. My own clients' addresses appeared on it, so at least some entries are simply addresses that connected to the server. Beyond that its meaning is not established. It is not a count of bots, and it is not a working peer-to-peer network.

- The server sends the same list on both ports. Of the 697 addresses advertised on the second port, 679 (97%) were also advertised on the first.
- The bots do nothing with it. The 3 December build has no code to read it. The 6 December build reads
  it into a table and never uses the table. No build listens on the port the list gives, and no bot
  connects to another bot.
- Whether a listed machine is infected and running is not confirmed. Nothing listens on the listed
  port by design, so there is no outside test.
- These are addresses, not machines. Many are home connections whose addresses change; about 12% of new arrivals looked like such a change.
- No advertised address was an attack target. None is among the 4,494 target addresses, and none falls inside the targeted blocks that could be read (49 of 51).
- None of the 951 is among the 987 different IP addresses in the built-in proxy list.

**About 40 to 45 addresses first seen per day.** Over the last eight full days the median was 44. This is a rate of first sightings, not a measured recruitment rate.

## Who is in the list

I looked up ten of the most-advertised addresses in a public scan index and contacted none of them.

- Four were home cable or DSL connections with TCP port 5555 open. That is the Android Debug Bridge, a
  remote-control port found on Android TV boxes and similar devices, and a well-known way in.
- One was a server on a telecom carrier's network, without that port.
- Five were servers at hosting companies.

The four home devices look like victims: they are household devices on the server's list. The open
debug port is a common weak point on such devices, but none of the four builds has code to use it, so
how this program reached them is not known. Whether the carrier server and the five hosting servers
are infected I cannot establish from the public index.

By the country where each address's network is registered, the addresses are led by Germany (250), the United States (97) and China (87). Two more countries would rank beside these only because of the two hosting groups described next; I count those groups on their own.

Two concentrations of hosting servers stand out.

- 80 addresses at one hosting company in South America. The public index shows only SSH on the ones
  sampled.
- 70 addresses at one large hosting network in the Middle East, whose machines commonly run proxy
  services. Whether those machines are infected, or are proxies the bots connect through, I cannot
  tell from the public index.

How either group came to be in the list is not known. About half of each group was already in the list on the first day.

## How the network gets new machines

The evidence here is thin, and the first two versions of this report got part of it wrong: they said no
build spreads until the server orders it. The builds have two ways to spread, and that is true of only
one of them.

**Over SSH, to machines the victim already uses.** All four builds carry a routine that takes root's
SSH keys and the hosts named in root's `known_hosts` file and installs the bot on up to 25 of them. In
the 3 December build I traced when it runs: at start-up, in a thread of its own, once. No order from
the server is involved. Two things stop it. It leaves a lock file and does not run again while the file
is there. And the build first checks whether it is in a virtual machine or a container, and does not
start the thread if it is. For the other three builds I have the routine and the same checks from text
in the files, and have not traced when it starts.

This agrees with the earlier work cited at the top, which reported both points first. It also explains
the lab run that the first two versions of this report leaned on. That run was in a virtual machine,
for 90 seconds: the build installed its persistence and its login key
and never started the spreading routine. That is what the check predicts, and it says nothing about
what the build does on a real machine.

Spreading of this kind reaches only hosts a victim already logs in to. A honeypot never sees it, and
neither does a watch on the server's orders. It is a candidate answer to how servers at hosting
companies come to be on the address list: one machine that holds keys to others.

**By scanning.** The 6 December build picks random addresses and tries exploits for home routers and
similar devices; that is read from its code. It does not start scanning by itself: the switches that
enable it are set inside the command handler. Which command sets them I have not identified. For the
3 December build I have less: a telnet login routine and a password list in the file, but I have not
read scanner code in it, and the earlier work describes no random-address scanner in it.

On the two ports I watched, the server sent orders named for scanning once in about eleven days: a
burst of nine within about a minute on 16 December, each naming a range of addresses. None of the four
builds I hold has that command; a bot running any of them would ignore it. So either a build I do not
hold was connected, or the orders did nothing. The method name `conn` above points the same way. No
other order to scan or to spread was sent on any other day.

My honeypot sensors add little. Of the 951 listed addresses, 8 have ever appeared at my sensors, three
of them while the list was being recorded, and none of the 150 addresses in the two hosting groups. But
none of the nine ordered ranges included my sensors, and spreading through a victim's own SSH keys would
never reach them. So this shows only that the listed machines were not scanning at random unprompted.
My sensors also cover SSH and web services, and the four home devices above point to a different way
in, an open debug port.

Where most new machines come from is not established. The candidates are the SSH spreading built into
every build, scanning by builds I do not hold, the exploits in the 6 December build, scripts the server tells bots to fetch, separate scanning machines, bought access, and installation on machines another operation already controls.

## How I observed the server

From 9 to 20 December 2026 I ran clients of my own that connected to the control server the way the
builds do and recorded what it sent. The recording runs from the early morning of 9 December to the morning of 20 December, with no break longer than 14 minutes on either port. The ten full days are 10 to 19 December. There were four clients in all, in three networks, and between two and four of them were connected at any time. One watched the second port for the whole period; the
other three watched the first port for parts of it.

What they sent the server: each client sent the registration message that the builds send, once per
connection. It gives a build name, some figures about the machine and an address, and it carries no
credentials. The client on the second port also answered the server's keepalive; the other three
answered nothing. No client sent anything else.

What they did with what the server sent: nothing. They carried out no attack order, scanned nothing,
ran no command, and reported no credentials. The server addressed proxy sessions to them one at a time,
as it does to any connected machine; they opened none of them and relayed no traffic. They contacted no target and no machine on the address list, and they did not fetch the scripts the server pointed bots at on 13 December.

This account rests on a review of each client's code when it was deployed, which found one place in three of the clients, and two in the fourth, where anything is sent, and on the clients' own logs for the whole period.

The addresses my clients connected from appeared on the server's address list. I removed them from
every count in this report: three addresses, two confirmed from my own records and a third identified
from its timing on the list.

## What I did not do

- I did not connect to any machine in the list, and I probed no target.

## Indicators

The four builds, by SHA-256:

| Captured | Build | SHA-256 | Size |
|---|---|---|---|
| 28 November | guardian, x86-64 | `022121502f8f793b4e205995d703130dd773364f40ef65c569e72e810db19ead` | 268,048 bytes |
| 30 November | guardian, ARM | `6dd6f54aff72c43f1de9948b28cf73a1455c33f9073ffb284ac655e2f29f4d08` | 258,092 bytes |
| 3 December | kestrel, x86-64 | `9744fb841ebb1e18ff0c9da65f67d27861cdd78c5e96b9ee82bdf4639443c33e` | 228,168 bytes |
| 6 December | kestrel, x86-64, as captured (compressed) | `91dbf1dcceeef007eb6fc1589d6047f55afab6ed9eb57a35944549fa8633fffa` | 137,008 bytes |
| | the same, unpacked | `51bb3723759e5252f13b93b051b762f19f9eeda9ba44b3c9a05724d15cd5591d` | 413,696 bytes |

The 3 December hash is the one in the earlier work cited at the top. That note also gives the control
server, the login key and the proxy list. All four builds share those three, so they apply to all four, and I do not repeat them here. The note's file and service names are another matter: many contain the build name "kestrel", and the two November builds use "guardian" in the same places. They contain the service name `guardian.service` where the December builds have `kestrel.service`, and file names beginning `.guardian` where the December builds have `.kestrel`. A search for the Kestrel names alone will miss a Guardian infection. One service name in that note's list, `milkd.service`, is in all four builds. These names are read from text in the files; I did not watch a Guardian build install itself.

I ran the YARA rule published in that note, unchanged, against my files. It matches the 3 December build, and the 6 December build once that is unpacked. It does not match either November build, and it does not match the 6 December build as captured, which is compressed.

I am not publishing the detection rule, the keys, the address list or the targets. The rule is built
on the operator's keys. The listed addresses are machines whose owners may be victims, and the targets
are people being attacked.


## Open questions

- How many working machines stand behind 951 addresses?
- Are the hosting servers on the list infected, and if so, how?
- Who uses the proxy service?

## Changes since first publication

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
