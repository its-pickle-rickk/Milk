# Milk: one botnet, built under the names Guardian and Kestrel

*Phoenix A honeypot project · all dates UTC*

**In short.** Guardian and Kestrel are not two botnets. They are names compiled into different builds
of one program, whose operator calls the code Milk. I assess with high confidence that one operator or group runs
all of it from one control server. The server takes connections on two ports and sends the same attack
orders to both, within a second of each other. Over about eleven days in December 2026 it sent about 14,400 attack orders against about 5,100 targets: mostly one-minute floods, in the pattern of a DDoS-for-hire service. It also sent every bot a list of about 940 addresses that it presents as members of the network. That list is the operator's roster, not a count of working bots. Of ten listed addresses I looked up, four are home devices
that look like victims; the status of the other six is not established. The listed machines do not go
looking for new ones.

**Earlier work.** One of the four builds, the Kestrel build of 3 December, was taken apart in public on
the day it appeared: "Reverse Engineering Kestrel: A Linux Proxy and DDoS Bot That Hides Its C2 Behind
ChaCha20 and STUN", by the GitHub user debugactiveprocess, published 3 December 2026
(https://github.com/debugactiveprocess/notes). That note covers the one build in more detail than this
report does, and its indicators are there. This report adds the other three builds, the evidence that
one operator is behind all four, and a view of the operation at work over eleven days.

**Where the figures come from.** The builds were captured by my honeypots. The figures on orders, the
address list and proxy sessions come from watching what the control server sends to its bots. I took
part in no attack and relayed no traffic.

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

**Why one operator.** The builds come from at least three different compilers, yet they carry the same
operator-chosen secrets, byte for byte.

- All four use the same key to encrypt their configuration.
- All four plant the same login key on infected machines, so that its holder can get back in.
- The Guardian and Kestrel builds are set to connect to the same control server on the same port. The
  6 December build connects to the same server.
- All four embed the same fixed list of 1,569 proxy addresses.
- The two December builds share an unusual constant in the cipher that protects their traffic. For the
  Guardian builds this is inferred from their identical configuration, not read out separately.

The Guardian and Kestrel x86-64 builds have the same configuration, entry for entry, except for the
name the bot gives itself. The Kestrel build still uses "guardian" for its internal lock names.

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

All four share the core: flood attacks, a SOCKS5 proxy with a small web control page, spreading over
SSH, theft of cloud credentials from files and environment variables, and a list of 157 rival malware
names to kill.

The order above is the order of capture, not proof of the order of writing.

**Nothing newer has been found.** As of 16 December, the newest capture that belongs to the family is
the 6 December build. Of the 39 files captured after it, 37 were examined and do not match. The other
two could not be unpacked; how they arrived and what they were built for mark them as a different
family, Mozi. Of 27 further files captured up to 21 December, none matches: 20 were examined in full, and 7 larger ones were checked for the login key every build of this family plants. The network was still handing out attack orders two weeks after the newest build was captured.

**Detection.** A YARA rule anchored on the shared secrets and on text from the proxy control page
matches all four builds and nothing else among the 144 different files my honeypots had captured. The
6 December build is compressed and matches only after unpacking. The rule is not published with this
report.

## One stream of orders, two ports

The control server takes bot connections on two ports. The Guardian and Kestrel builds use the first by
default. The installer for the 6 December build points it at the second. Both ports carry the same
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

**About 1,300 orders on a typical day, after two rises.** On the ten full days the count ran from about 600 to about 2,580, with a median of 1,276. The operator raised the volume twice. Partway through it doubled, from about 600 a day to about 1,200. Then it rose again, to about 2,000 on 18 December and about 2,600 on 19 December, the busiest day recorded. Both steps show on one port recorded the same way throughout, so they are the operator's doing. Two days are too few to say the second step is a new level.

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
ordered are among them; the one that is not was ordered twice, and never again. No method name first appeared after 16 December.

**What is aimed at.** 23% of orders go to port 80, 18% to port 53 and 9.5% to port 443. The orders to port 53 are mostly plain floods of DNS servers, not amplification. About 13.5% go to the default ports of game services: Xbox Live and Call of Duty (6.1%), GTA Online (2.8%), Minecraft (1.5%), FiveM (1.2%) and others. The mix shifted from 18 December. Port 2000, almost unused before, took 12% of orders from then on, and port 161, the default of SNMP, took 4%; I have not identified the service aimed at on port 2000. Orders to the default port of IPsec VPN gateways, 1.5% until then, stopped. These labels come from default port
numbers; I probed no target.

**Who is aimed at, by network.** I looked up the network of each target address in a public routing
table held on my own machine, so that no target address was disclosed to anyone. Going by network names,
about 40% of the address targets sit in hosting, cloud and content-delivery networks and about 60% in
consumer and business internet providers. The largest single networks are Cloudflare (13%, which means websites behind it) and Amazon (11%), followed by Google Cloud, Orange Polska, OVH and Comcast. By the country where the network is registered, which is not always where the machine is, 51% are in the United States, 14% in Poland, about 4% each in France and the United Kingdom, and under 3% in Germany. The Polish share is
mostly home internet providers.

This is the order book of a booter service: many short attacks on game servers, websites and home
connections, chosen by customers.

**Most targets are hit once.** 66% of targets appear in one order, 26.5% in two to five, 6% in six to twenty, and 1.4% in more than twenty. The longest-running case spans the whole recording, eleven days from first order to last.

No new capability arrived during the period.

I do not publish targets. A target is someone being attacked.

## The proxy side

Every build runs a SOCKS5 proxy with user accounts and a web control page, and the server sends account
lists and proxy sessions to individual bots. The program is built to offer proxy access through
infected machines. Who uses it is not established.

From the share of session numbers observed, roughly 46 to 87 machines were taking proxy sessions up to 16 December. The same calculation for the last four days recorded gives about 27. Whether fewer machines were taking sessions by then, I have not established. This is the
only count of machines, as opposed to addresses, that the data gives, and these machines were connected
to the server at the time.

The 1,569 proxy addresses built into every build are a different thing. They are other people's proxies
that the program connects out to: no login, three proxy protocols, about a quarter of them in one
network. The 3 December build sends its HTTP/2 website flood through them, so that the
attack reaches the target from the proxy's address and not the bot's. The proxy service above does not
use them: it relays a customer's traffic straight from the infected machine. Who owns those machines is not established, and I do not
publish them.

## The address list

**About 940 advertised addresses.** The control server regularly sends each bot a list of addresses
that it presents as other members of the network. Across the recording those lists named 936 different IP addresses. The end of each list was not always readable, so the full advertised set is larger.

This is a roster the operator keeps, not a count of bots, and not a working peer-to-peer network.

- The server sends the same list on both ports. Of the 700 addresses advertised on the second port, 682 (97%) are among the 936.
- The bots do nothing with it. The 3 December build has no code to read it. The 6 December build reads
  it into a table and never uses the table. No build listens on the port the list gives, and no bot
  connects to another bot.
- Whether a listed machine is infected and running is not confirmed. Nothing listens on the listed
  port by design, so there is no outside test.
- These are addresses, not machines. Many are home connections whose addresses change; about 12% of new arrivals looked like such a change.
- No advertised address was an attack target. None is among the 4,494 target addresses, and none falls inside the targeted blocks that could be read (49 of 51).
- None of the 936 is among the 987 different IP addresses in the built-in proxy list.

**About 40 to 45 addresses first seen per day.** Over the last eight full days the median was 44. This is a rate of first sightings, not a measured recruitment rate.

## Who is in the list

I looked up ten of the most-advertised addresses in a public scan index and contacted none of them.

- Four were home cable or DSL connections with TCP port 5555 open. That is the Android Debug Bridge, a
  remote-control port found on Android TV boxes and similar devices, and a well-known way in.
- One was a server on a telecom carrier's network, without that port.
- Five were servers at hosting companies.

The four home devices look like victims: they are household devices on the operator's roster. The open
debug port is a common weak point on such devices, but none of the four builds has code to use it, so
how this program reached them is not known. Whether the carrier server and the five hosting servers
are infected I cannot establish from the public index.

By the country where each address's network is registered, the addresses are led by Germany (244), the United States (96) and China (86). Two more countries would rank beside these only because of the two hosting groups described next; I count those groups on their own.

Two concentrations of hosting servers stand out.

- 80 addresses at one hosting company in South America. The public index shows only SSH on the ones
  sampled.
- 68 addresses at one large hosting network in the Middle East, whose machines commonly run proxy
  services. Whether those machines are infected, or are proxies the bots connect through, I cannot
  tell from the public index.

How either group came to be in the list is not known. About half of each group was already in the list on the first day.

## The listed machines do not recruit

If the machines in the list were looking for new victims, they would show up attacking my honeypot
sensors. They do not.

- Of the 936 addresses, 8 have ever appeared at my sensors. Three of those did so while the list was being recorded.
- Of the 148 addresses in the two hosting groups, none has appeared.

This holds for SSH and web attacks.

The program can spread. The 3 December build can scan random addresses for SSH and telnet logins, and
the 6 December build adds exploits for home routers and similar devices. Neither starts on its own:
scanning begins only when the server orders it and names the range. In a lab run with no server to talk
to, the 3 December build did not scan. In the period recorded the server ordered scanning once, a burst of nine orders within about a minute on 16 December, on both ports.

So new machines come mostly from somewhere other than the listed bots: scans the operator orders now
and then, separate scanning machines, bought access, or installation on machines another operation
already controls. Which of these feeds most of the network is not established.

## What I did not do

- I did not connect to any machine in the list, and I probed no target.
- I am not publishing indicators for this family. Those for the 3 December build are in the earlier
  work cited at the top.

## Open questions

- How many working machines stand behind 936 addresses?
- How do the hosting servers get compromised?
- Who uses the proxy service?

## Changes since first publication

- The first version, published 21 December 2026, gave figures as of 16 December. This version extends
  them: about eleven days in place of nine, about 14,400 orders in place
  of 9,400, about 5,100 targets in place of 3,600, 936 listed addresses in place of 780.
- New in this version: the second rise in daily volume on 18 and 19 December; the shift in targeted
  ports from 18 December; the two-port agreement over the whole recording; a fresh message sample; and a
  check of 27 newer captures, none of which belongs to the family.
- Corrected: the scanning burst on 16 December was nine orders, not eight. "Most of both groups were
  already in the list on the first day" is now "about half". The two hosting groups are larger than
  first reported (80 and 68, not 59 and 43): the first counts were taken more narrowly, and one group
  has also grown.
- The first version's country list included two countries that ranked high only because of the two
  hosting groups. Those addresses are now counted with the groups, and the list is brought up to date.
- Left as of 16 December, because it cannot be recomputed the same way: the estimate of machines taking
  proxy sessions.
