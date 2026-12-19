---
title: Graphene OS
date: 2026-12-17
description: My degoogling intensifies! A quick breakdown of my experience deploying Graphene OS
image: /images/movingblocks.png
type: post
tags:
    - GrapheneOS
    - blog
    - degoogling
url: /graphene-os
draft: false
keywords:
    - graphene
    - GrapheneOS
    - degoogling
---

## Goodbye Adroid OS, Hello Graphene OS!
<img src="/images/graphene-os-boot.jpg" alt="Graphene OS screen while booting up" width="700" height="700">

You might be wondering why that image is so poor. The reason is because the picture was taken from my smashed up Pixel 3a. It had a good run!

Anyway, here's a bit from their website: 
> *[GrapheneOS](https://grapheneos.org "link to graphene os website") is a privacy and security focused mobile OS with Android app compatibility developed as a non-profit open source project. It's focused on the research and development of privacy and security technology including substantial improvements to sandboxing, exploit mitigations and the permission model. It was founded in 2014 and was formerly known as CopperheadOS.*

Spend enough time peering into online privacy circles or looking into degoogling your life and you'll hear about projects like GrapheneOS. I've been focused on degoogling my life, and have always tried to be deliberate in chosing software with respects to my privacy, so looking into Graphene OS was a natural move for me. 

## My Process
After I decided this was a project I wanted to do, I dragged my feet a bit with getting a new phone. That's because Verizon offered to send me a Pixel 11 Pro for free (given I stay in the contract for 3 years, which I will because time flies and 3 years is like next week nowadays), and it was a bit difficult to avoid the appeal of a top of the line, ready-to-go phone. 

### Phone Choice
Unfortunately, I wasn't able to use that phone because Verizon locks the bootloader, and bootloader access is needed to upload the GraphneOS software. So, I bought a Pixel 10a and put GrapheneOS on it. There are two options for putting GraphneOS on your phone: command line or web installer. I opted for the web installer. [The instructions](https://grapheneos.org/install/web "link to GrapheneOS web installer instructions") were clear and concise, and the whole process took roughly 30 minutes. Pretty quick, and quite easy.

### eSIM issue
After that came the whole eSIM business, and having my wireless provider transfer my line to the new device via the IMEI number. That had a bit of a hiccup. It turns out that on new Pixels like my 10a, the SIM management interface somtimes doesn't get properly initiated. So what happened is that the rep took my IMEI number to my new 10a, and tried to move the line to that phone, but had no luck. She was at a loss of suggestions, so I told her I'd do a little research and get back to her.

It turns out that if you temporarily insert a physical SIM card into a new Pixel phone that is having this issue, it will initiate the SIM management interface, which hadn't properly initiated with my installation. That did the trick in my situation, and then my wireless carrier was able to move my line to my new Pixel 10a.

### Experience
I've had Graphene OS on my phone for a few days now, and it's great! I'm still exploring some of the features, but so far, it's really buttoned up and performing perfectly. I'm being mindful of apps that I'm putting on my phone, and how I do so. My approach:
- *No more Google apps or Instagram except for [sandboxed version of Google Play](https://grapheneos.org/usage#sandboxed-google-play "link to Graphne OS doc on sandboxed Google Play")*
- *See if I can find apk file, and download directly*
- *If not, check F-Droid for download*
- *If not found on F-Droid, download from sandboxed Google Play*
