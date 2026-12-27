---
title: ListenBrainz Widget
date: 2026-12-26
description: A recent move from last.fm to Listenbrainz required a new widget. I ended up customizing my own.
image: /images/listenbrainzwidget5.png
type: post
tags:
    - listenbrainz
    - music
    - blog
url: /listenbrainz-widget
draft: false
keywords:
    - listenbrainz
    - last.fm
    - now playing widget
    - listenbrainz widget
    - listenbrainz now playing widget
---

## Goodbye Last.fm, Hello ListenBrainz!
Earlier in the year I learned from a Mastodon friend about ListenBrainz as an alternative of Last.fm. Having just got back into using Last.fm for scrobbling, I didn't think much of it, but as the months went on, I ended up learning a bit more about ListenBrainz, and the larger MetaBrainz family of tools. Not only do I like the opensource nature of the project, but they've also got a [list of goals (and ant-goals)](https://listenbrainz.org/about/ "link to Listenbrainz about page") that are easy to get behind. 

So I recently made the switch, and that meant finding a new 'now playing' widget solution. Here's my [final-ish, mnml solution](https://yelof3.github.io/listenbrainz-widget/index.html "link to github pages landing page for my Listenbrains widget project"). And here's the widget in action.

<iframe
  src="https://yelof3.github.io/listenbrainz-widget/listenbrainz-now-playing.html"
  width="460"
  height="110"
  style="border:none; margin-left:0; border-radius:20px; overflow:hidden;"
  title="Now Playing on ListenBrainz"
  loading="lazy">
</iframe>

## My Process
Once I realized that I wanted to use Listenbrainz for scrobbling, I set out to look for an adequate 'now playing' widget that I could employ on this site. After trying two insufficient ones, I came across a widget from the same Mastodon friend- in organic search results! And sure enough, his widget would do the trick. 

## Fork
I decided to fork the project for a few reasons. First, I wanted to make some significant design changes to the widget, so that it more closely resembled the Last.fm widget that I was uisng and was quite fond of, design wise. Secondly, this setup had an issue with scrobbles coming across through Volumio plays, where the artwork was taking quite a long time to populte, if at all. 

## The Fix
To address the delayed artwork lookup or no match situation in the MusicBrainz database, I made a few changes to the original project. 

First, I moved the MusicBrainz search to the back, behind a ListenBrainz lookup, which is faster and not rate-limited like the MusicBrainz public search. ListenBrainz has its own metadata lookup endpoint, /1/metadata/lookup/, which takes an artist and recording name and returns the matched release. It's much more tolerant of frequent requests than the MusicBrainz search.

Second, as a failsafe for the ListenBrainz lookup, I used Apple's iTunes Search API as a backup to ListenBrainz queries. It needs no token or account, and tolerates messy titles well (yep, my collection still has a few). The widget would search it after the ListenBrainz attempts fail. If the first search finds nothing, it tries again with the title alone and then with the artist and album. A result is only used if the artist matches, along with either the track title or, in the final search, the album. 

Musicbrainz queries, which were the primary method for pulling in album artwork on the original project, is now the 3rd, often unused method, as the ListenBrainz and Itunes lookups usually take care of the job before it gets to that point. 

Here's a look at the widget when I'm not currently listening to music, and the widget is 'sleeping'. 

<img src="/images/listenbrainzwidget6.jpg" alt="screenshot of Listenbrainz widget" class="no-radius">
