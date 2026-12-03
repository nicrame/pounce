### pounce v3.2 - TLS-only IRC bouncer fork

This is fork of pounce. A multi-client, TLS-only IRC bouncer.
Project website is https://git.causal.agency/pounce .

Because of the way I use it, I had to make some changes that will make things
easier for me. Some of them (but not all) were made with help of AI.

Here is the list of changes that are made in this fork:

* 02.12.2026 - Add description and changelog to README.MD, and example.config.
  Since I'm planning to add some more changes i think i should list them here.
  Also i've created example.config file, that can be used to understand,
  and create own .conf files used by the pounce bouncer.

* 01.12.2026 - Add playback-delay option.
  Delay delivery of buffered messages to each newly connected client 
  for the specified number of seconds after initial state synchronization.
  For clients without the server-time or causal.agency/consumer capabilities,
  fresh NAMES and channel MODE replies are delivered before the backlog.

  The reason for that is that I use some older IRC clients, that are not IRCv3
  compatible, so for example receiving history messages from channels didn't
  work (they were sent from pounce, but ignored by clients due to still waiting
  for channel sync with receiving nicknames list first).

  So the playback-delay (-D argument) was added. The manual (pounce.1 file)
  describes how to use it. With "0" option it can be disabled so it will work
  fine with newer clients.

* 30.11.2026 - Conver QUIRKS.7 and README.7 documents to MD format.
  It is much easier to read those now, and GitHub also format them correctly.

Below is the oryginal reademe (readme.7 file) content:

---

README(7) - Miscellaneous Information Manual

# NAME

**pounce** - IRC pouncer :3

# DESCRIPTION

pounce(1)
is a multi-client, TLS-only IRC bouncer.
It maintains a persistent connection
to an IRC server,
acting as a proxy and buffer
for a number of clients.
When a client connects,
any messages received
since it last disconnected
will be relayed to it.
Unlike some other bouncers,
**pounce**
uses a single buffer
for all IRC messages,
which acts as a queue
from which each client
reads messages independently.

**pounce**
speaks regular modern IRC
to both servers and clients,
using the
**server-time**
extension to indicate
when messages originally occurred.
Clients identify themselves to
**pounce**
by their IRC usernames.
See
QUIRKS(7)
for notes on connecting
**pounce**
with particular networks and clients.

# RATIONALE

As a former
znc(1)
user,
I was dissatisfied with the multi-client experience it offered.
I wanted to connect from both my laptop and my phone
and have full chat history on both.
With
znc(1),
my options were either having both clients
spammed with redundant history every time they connect,
or having one client consume the buffer
and the other get no history at all.

With a multiple-consumer ring buffer,
each client has its own place in the history
and can be brought up to date independently.
Additionally,
by expecting clients to implement the
**server-time**
extension,
all events can be accurately replayed,
rather than being limited to messages.

# INSTALLING

**pounce**
requires
**libtls**,
provided by either
[LibreTLS](https://git.causal.agency/libretls/about)
(for OpenSSL)
or by LibreSSL.
**pounce**
and
**libtls**
may be packaged for your system.
Check the Repology pages for
[pounce](https://repology.org/project/pounce/versions)
and
[libretls](https://repology.org/project/libretls/versions).

**pounce**
primarily targets
OpenBSD,
where it is sandboxed with
pledge(2)
and
unveil(2).
FreeBSD,
Linux and macOS
are also supported.

    ./configure
    make all
    sudo make install

If installing
**libtls**
manually to
*/usr/local*,
for example,
make sure
*/usr/local/lib*
appears in
*/etc/ld.so.conf*
or
*/etc/ld.so.conf.d/\*&zwnj;*
and be sure to run
ldconfig(8)
once the library is installed.
Set
`PKG_CONFIG_PATH`
for
**./configure**
to find it.

    PKG_CONFIG_PATH=/usr/local/lib/pkgconfig ./configure

On
OpenBSD
the recommended way to run
**pounce**
is with the process supervisor
[kitd](https://git.causal.agency/kitd).

## Additional Components

Additional functionality can be provided
by special-purpose clients connected to
**pounce**.

[litterbox](https://git.causal.agency/litterbox)
provides logging and search.

pounce-notify(1)
provides notifications
by running an external command.
Configure with
**-&#45;enable-notify**
to build.

# FILES

*bounce.h*

> declarations and common functions

*bounce.c*

> configuration and event loop

*local.c*

> local server binding

*server.c*

> remote server connection

*client.c*

> remote client connections

*state.c*

> state shared between clients

*ring.c*

> buffer between server and clients

*config.c*

> getopt\_long(3)-integrated
> configuration parsing

*xdg.c*

> XDG base directories

*dispatch.c*

> SNI socket dispatch

# CONTRIBUTING

The upstream URL of this project is
&lt;[https://git.causal.agency/pounce](https://git.causal.agency/pounce)&gt;.
Contributions in any form can be sent to
&lt;[list+pounce@causal.agency](mailto:list+pounce@causal.agency)&gt;.
For sending patches by email, see
&lt;[https://git-send-email.io](https://git-send-email.io)&gt;.
Mailing list archives are available at
&lt;[https://causal.agency/list/pounce.html](https://causal.agency/list/pounce.html)&gt;.

Monetary contributions can be
[donated via Liberapay](https://liberapay.com/june/donate).

# SEE ALSO

calico(1),
pounce(1)

Central logging with full-text search:
[litterbox](https://git.causal.agency/litterbox)

June McEnroe,
*IRC Suite*,
[https://text.causal.agency/010-irc-suite.txt](https://text.causal.agency/010-irc-suite.txt),
June 19, 2020.

Causal Agency - October 21, 2023
