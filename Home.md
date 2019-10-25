

<br style="clear: both;" />
<div id="twitter">
<script src="http://widgets.twimg.com/j/2/widget.js"></script>
<script>
new TWTR.Widget({
  version: 2,
  type: 'profile',
  rpp: 8,
  interval: 6000,
  width: 'auto',
  height: 600,
  theme: {
    shell: {
      background: '#880000',
      color: '#ffffff'
    },
    tweets: {
      background: '#ffffff',
      color: '#000000',
      links: '#bb0000'
    }
  },
  features: {
    scrollbar: true,
    loop: false,
    live: false,
    hashtags: true,
    timestamp: true,
    avatars: false,
    behavior: 'all'
  }
}).render().setUser('wraithbotpack').start();
</script>
</div>
</div><!-- #right-float -->

= Welcome to the Wraith IRC Bot official project site. =

== About ==
Wraith is an open source [http://en.wikipedia.org/wiki/Internet_Relay_Chat IRC] [http://en.wikipedia.org/wiki/IRC_bot bot] written in C++.  It has been in development since late 2003.  It is based on [http://www.eggheads.org Eggdrop] 1.6.12 but has since evolved into something much different at its core.

=== Goals ===
Wraith aims to be a secure and easy to setup and manage botnet, compared to eggdrop. A botnet can be setup in a matter of minutes and updated later with 1 command.  Leaf bots save no files locally, but rather store configuration in their own binary.  Hubs do not connect to IRC, and keep a local encrypted copy of the userfile.  It is meant for use on IRC servers without services as a means of protecting an IRC channel from takeover, and easily controlling channels.  Please see the [wiki:Features features page] for a full list as well as the [wiki:FrequentlyAskedQuestions FAQ].

Wraith can be setup on FreeBSD, Linux, OpenBSD and !OpenSolaris shells. It does not support modules or TCL currently.

== Getting Started ==
'''To get started please see GettingStarted'''

== Development ==
To contribute please see our [wiki:Contributing] guide.

You can also follow us on twitter under [http://twitter.com/wraithbotpack wraithbotpack]

For official release announcements send an email to: wraith-announce-subscribe@botpack.net

Also see our other [wiki:MailingLists Mailing Lists]

== Current Stable Version ==
[milestone:1.4.8] (Crossed out just means it has been released)

== Planned milestones ==
[[PlannedMilestones]]

'''Need shell or hub hosting for your bot? Use coupon wraith at [http://www.xzibition.com/shells.php Xzibition] for 30% off'''

== Wiki pages ==
 *  [wiki:Documentation]
 *  FrequentlyAskedQuestions
 *  AuthSystem
 *  BotConfig
 *  BotnetSetup
 *  BotSetup
 *  PackConfig
 *  [wiki:Updating]
 *  [wiki:Contributing]
