For over five years, the Bibliotheca Anonoma has been archiving internet folklife from Something Awful, 4chan, and 

Now that we're  it's time for us to significantly restructure the organization and grow out of our roots.

## The Situation

The Bibliotheca Anonoma has been hosted on Github using the Git-based Gollum wiki engine. This was not an accident, or a temporary gig: We chose Github because it offered free hosting, built-in spam protection, and 

### The Team

The Bibliotheca Anonoma has held a core team of three members: Antonizoon, Hagamablabla, and Amersel. However, many, many users have come by and contributed content or worked with us, from Jkid (of the Yotsuba Society), to Sarafan of the late Wikichan, and Vyrd from `vryd.net`. 

Anyone is free to help out where you can, whenever it's convenient. Thus, one major goal for the restructuring is to make it easier for users to help out.

## The Blog 

The blog will be our primary announcement system for the latest events, projects, and acquisitions of the organization. Since it is essentially a news reporting system, it will probably become an important record of the things we did, and the things we saw on the internet in itself. 

### The Twitter Account

We'll be putting together a Twitter to announce the latest projects we're involved in, and the latest works we've collected.

You can check it out at @BAnonoma. (@bibanon was already taken by a Japanese pop band, darn).

### The YouTube Account

The Bibliotheca Anonoma has a special YouTube account, where our videos are uploaded. The account also doubles as an aid to our archival efforts, where important videos are added to our playlists, and archived using youtube-dl for later.

And most of all, users can just look through our videos, our playlists, and even our subscriptions to check out what's interesting. 

## The BBS Textboard

The Bibliotheca Anonoma will be using a public anonymous textboard as the primary collaboration tool. This will replace the IRC (which doesn't show what people already said, has a minor barrier to entry, and can feel lonely when nobody's around), though we will use the IRC at `irc.rizon.net #bibanon` when fast public conferences are necessary.

In our experience, the best way for the community to just jump in freely and contribute or discuss is via an anonymous forum. And this way, 4chan users can feel right at home.

We'll set up a the Node.js-based <http://atob.kthxb.ai> on a free Red Hat Openshift app engine.

To save on hosting costs and disk space (we only get 2GBs) though, we're sticking to pure text for the actual posts. To post images, just upload them to Imgur and post the link: `atob` allows users to view them just by rolling over.

The structure of the board will be as follows:

* **Projects** - Official Project threads. Discussion for projects we're currently doing. (viewtype: gallery)
* **Discussion** - General discussion goes here. It's meant to be a hub for your own projects, or just a place to talk to and connect with other archivists. There hasn't really been that kind of place on the internet.
* **Submission Box** - Just dump a link you find interesting, and we'll check it out, or even add it to our collection. We'll be contributing links ourselves as well. This will probably also make a great place to find cool links. (viewtype: list with comment preview)
* **Blog Comments** - Maybe we could somehow embed the textboard into the blog for quick and easy comments. (viewtype: list with comment preview)

## The BASC Archival Engine

We're putting together a quick and dirty Linux virtual machine (and an installation guide for people already using Linux, or those with a Raspberry Pi) that contains all the tools you need to archive sites on your own. 

This is specifically designed to help JKid's life easier by saving him time. Look, he was archiving entire websites... by hand! That takes tons of dedication. Not that it was bad, because that's how he created the entire Yotsuba Society 4chan Thread Archives, but computers do things better and more quickly, so you can spend your time on greater tasks.

We will also create a special script for the BASC-Archiver library that will automatically download 4chan threads based on a certain regex. This will be useful on our own low-power archival server, perhaps to grab "best of 4chan" or "baww" on /b/.

### RPi Archival Engine + Backup Media

Blu-rays are dirt cheap. $0.50 per 25GB disc. So we'll be using a ton of these to store large amounts of random data, such as 4chan threads. Though we will upload them to the Internet Archive or Stanford Digital Repository at our first opportunity.

We used to use Camcorder MiniDV tapes which store 13GBs.

One day, if we ever have enough funding, we will probably buy an LTO tape drive, so we can store 6.5TB for just $30 a tape.