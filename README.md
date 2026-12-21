# Milk: one botnet, built under the names Guardian and Kestrel

*Phoenix A honeypot project · all dates UTC*

**In short.** Guardian and Kestrel are not two botnets. They are names compiled into different builds
of one program, whose operator calls the code Milk. I assess with high confidence that one operator or group runs
all of it from one control server. The server takes connections on two ports and sends the same attack
orders to both, within a second of each other. Over about nine days in December 2026 it sent about
9,400 attack orders against about 3,600 targets: mostly one-minute floods, in the pattern of a
DDoS-for-hire service. It also sends every bot a list of about 780 addresses that it presents as members
of the network. That list is the operator's roster, not a count of working bots. Of ten listed addresses I looked up, four are home devices
that look like victims; the status of the other six is not established. The listed machines do not go
looking for new ones.

**Earlier work.** One of the four builds, the Kestrel build of 3 December, was taken apart in public on
the day it appeared: "Reverse Engineering Kestrel: A Linux Proxy and DDoS Bot That Hides Its C2 Behind
ChaCha20 and STUN", by the GitHub user debugactiveprocess, published 3 December 2026
(https://github.com/debugactiveprocess/notes). That note covers the one build in more detail than this
report does, and its indicators are there. This report adds the other three builds, the evidence that
one operator is behind all four, and a view of the operation while it runs.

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
family, Mozi. The network was still handing out attack orders ten days after the newest build was
captured.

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

This is one operator sending one stream of orders through two doors. It is the same conclusion the
builds give, reached from the live server.

Most of what the server sends is not attack orders. In a random sample of 1,169 readable messages from
the second port, 72% were housekeeping (address lists, relayed notices, server lists), 19% were proxy
sessions and proxy account settings, and 8.5% were attack orders.

## What the bots are told to do

These figures cover about nine days in December and both ports. They count orders, not attacks carried
out.

**About 9,400 attack orders against about 3,600 targets.** The order count uses the ten-second rule
given above. The server often repeats an identical order a minute or a few minutes later; counting
everything within five minutes as one order gives about 6,900.

Of the roughly 9,400 orders, 8,476 named an IP address, 885 a hostname or web address, and 46 a block
of addresses. Between them they named 3,615 different targets: 3,199 addresses, 384 hostnames and 32
blocks.

**About 1,200 orders on a typical day.** On the eight full days the count ran from about 600 to about
1,570, with a median of 1,207. The busiest day was 15 December. Partway through, the operator doubled
the volume, from about 600 a day to about 1,200, and it stayed there. The doubling shows on one port
recorded the same way throughout, so it is the operator's doing.

**Around the clock.** Orders are most frequent from 12:00 to 21:00 UTC and least frequent around 08:00
UTC. The longest pause was 2.6 hours, during which the server kept sending other messages. The hourly
shape does not locate the operator or the customers.

**Short attacks.** 58% of orders ask for 60 seconds, 19% for 120 seconds, 13% for 100 seconds and 5%
for 30 seconds. Almost nothing runs longer than a few minutes.

**Mostly plain floods.** The orders used 35 method names.

| Method | Orders | Share |
|---|---|---|
| udp | 4,485 | 47.7% |
| pps | 2,084 | 22.2% |
| udmux | 836 | 8.9% |
| tls | 646 | 6.9% |
| discord | 422 | 4.5% |
| https | 191 | 2.0% |
| tcpbypass | 160 | 1.7% |
| 28 other names | 583 | 6.2% |

Going by the method names, network floods are 83% of orders, website attacks 11%, methods named for a
game or chat service 6%, and amplification under 1%. These are counts of orders the server issued,
not of attacks carried out.

The 3 December build's command handler recognises 38 method names, read from its code one comparison at
a time, and the other three builds contain the same names. Thirty-four of the 35 names the server
ordered are among them; the one that is not was ordered twice.

**What is aimed at.** 22% of orders go to port 80, 21% to port 53 and 10% to port 443. The orders to
port 53 are mostly plain floods of DNS servers, not amplification. About 15% go to the default ports of game
services: Xbox Live and Call of Duty (6.1%), GTA Online (3.3%), FiveM (1.3%), Minecraft (1.3%) and
others. About 1.5% go to the default port of IPsec VPN gateways. These labels come from default port
numbers; I probed no target.

**Who is aimed at, by network.** I looked up the network of each target address in a public routing
table held on my own machine, so that no target address was disclosed to anyone. Going by network names,
about 40% of the address targets sit in hosting, cloud and content-delivery networks and about 60% in
consumer and business internet providers. The largest single networks are Cloudflare (13%, which means
websites behind it) and Amazon (10.5%), followed by Google Cloud, Comcast, Orange Polska and OVH. By the
country where the network is registered, which is not always where the machine is, 52% are in the United
States, 12% in Poland, and France, the United Kingdom and Germany have 3 to 4% each. The Polish share is
mostly home internet providers.

This is the order book of a booter service: many short attacks on game servers, websites and home
connections, chosen by customers.

**Most targets are hit once.** 67% of targets appear in one order, 26% in two to five, 5.5% in six to
twenty, and 1.5% in more than twenty. The longest-running case spans 8.8 days from first order to
last.

No new capability arrived during the period.

I do not publish targets. A target is someone being attacked.

## The proxy side

Every build runs a SOCKS5 proxy with user accounts and a web control page, and the server sends account
lists and proxy sessions to individual bots. The program is built to offer proxy access through
infected machines. Who uses it is not established.

From the share of session numbers observed, roughly 46 to 87 machines were taking proxy sessions. This is the
only count of machines, as opposed to addresses, that the data gives, and these machines were connected
to the server at the time.

The 1,569 proxy addresses built into every build are a different thing. They are other people's proxies
that the program connects out to: no login, three proxy protocols, about a quarter of them in one
network. The 3 December build sends its HTTP/2 website flood through them, so that the
attack reaches the target from the proxy's address and not the bot's. The proxy service above does not
use them: it relays a customer's traffic straight from the infected machine. Who owns those machines is not established, and I do not
publish them.

## The address list

**About 780 advertised addresses.** The control server regularly sends each bot a list of addresses
that it presents as other members of the network. Across about a week those lists named 780 different
IP addresses. The end of each list was not always readable, so the full advertised set is larger,
probably between 800 and 1,000.

This is a roster the operator keeps, not a count of bots, and not a working peer-to-peer network.

- The server sends the same list on both ports. Of 96 addresses sampled on the second port, 85 are among
  the 780.
- The bots do nothing with it. The 3 December build has no code to read it. The 6 December build reads
  it into a table and never uses the table. No build listens on the port the list gives, and no bot
  connects to another bot.
- Whether a listed machine is infected and running is not confirmed. Nothing listens on the listed
  port by design, so there is no outside test.
- These are addresses, not machines. Many are home connections whose addresses change; about 11% of
  new arrivals looked like such a change.
- No advertised address was an attack target. None is among the 3,199 target addresses, and none falls
  inside the 32 targeted blocks.
- None of the 780 is among the 987 different IP addresses in the built-in proxy list.

**About 43 addresses first seen per day.** Counting first appearances gives 42 a day at the end of the
week; counting addresses that first show up at the end of a list, where the server puts recent joiners,
gives 45. About four in five look like new devices. This is a rate of first sightings, not a measured
recruitment rate.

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

By country, the addresses are led by Germany (about 198), the United States (88), Canada (74), the
United Arab Emirates (68) and China (48).

Two concentrations of hosting servers stand out.

- 59 addresses at one hosting company in South America. The public index shows only SSH on the ones
  sampled.
- 43 addresses at one large hosting network in the Middle East, whose machines commonly run proxy
  services. Whether those machines are infected, or are proxies the bots connect through, I cannot
  tell from the public index.

How either group came to be in the list is not known. Most of both groups were already in the list on
the first day.

## The listed machines do not recruit

If the machines in the list were looking for new victims, they would show up attacking my honeypot
sensors. They do not.

- Of the 780 addresses, 8 have ever appeared at my sensors. One of those did so during the week the
  list was being recorded.
- Of the 102 addresses in the two hosting groups, none has appeared.

This holds for SSH and web attacks.

The program can spread. The 3 December build can scan random addresses for SSH and telnet logins, and
the 6 December build adds exploits for home routers and similar devices. Neither starts on its own:
scanning begins only when the server orders it and names the range. In a lab run with no server to talk
to, the 3 December build did not scan. In the period recorded the server ordered scanning once, a burst
of eight orders within about a minute on 16 December, on both ports.

So new machines come mostly from somewhere other than the listed bots: scans the operator orders now
and then, separate scanning machines, bought access, or installation on machines another operation
already controls. Which of these feeds most of the network is not established.

## What I did not do

- I did not connect to any machine in the list, and I probed no target.
- I am not publishing indicators for this family. Those for the 3 December build are in the earlier
  work cited at the top.

## Open questions

- How many working machines stand behind 780 addresses?
- How do the hosting servers get compromised?
- Who uses the proxy service?
