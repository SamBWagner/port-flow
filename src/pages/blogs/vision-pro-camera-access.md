---
layout: '../../layouts/BlogLayout.astro'
title: "How Can My Vision Pro App Augment Reality If It Can't See It?"
description: "My Vision Pro app can put text on a whiteboard. To read what's already there in real time, I'd need an enterprise licence."
publishDate: "December 16th, 2026"
---

Every few seconds I'd have to stop what I was doing, pick up my phone and point the camera at something I was already looking at.

This seemed like the perfect excuse to write an app for my Apple Vision Pro. I'm already wearing the cameras on my face. I figured I could leave my phone in my pocket and have the information I wanted pop up next to whatever I was looking at.

I thought the hard bit would be getting it to recognise things reliably. It hadn't occurred to me that I might have trouble getting the first image.

Apple requires an enterprise licence to get a live feed from the Vision Pro's main cameras. As an individual developer I can't apply for one, even to try something out on my own headset at home.

## What I'd like Apple to change

1. Open up camera access to individual developers so I can build an app in Xcode and try it on my own Vision Pro.
2. Let me decide which apps can use my cameras. Show me when they're in use and let me turn them off.
3. Give developers a way to put these apps on the App Store. I'd be quite happy to explain what my app does with the images as part of App Review.

## But, I've seen apps do this

This is the bit that confused me. I've seen apps put a mesh over everything in your lounge room as you walk around. How does an app know the shape of my coffee table if it can't see it?

[Apple does it for you](https://developer.apple.com/documentation/visionos/applying-mesh-to-real-world-surroundings). Your app gets the shape of the table, which is great if I want to bounce a virtual ball off it.

Say I'm learning Japanese and I want to translate what my teacher's writing on the whiteboard. I can stick a translation on the board and have it stay there as I walk around the room.

What I can't do is read what's on the board.

You could rub out every word on the board and write something completely different. As far as the mesh is concerned, nothing's changed.

## The camera API

Apple's actually got [sample code for accessing the main camera](https://developer.apple.com/documentation/visionos/accessing-the-main-camera). There's even an API to [get just the bit of the image I want](https://developer.apple.com/documentation/arkit/cameraregionprovider), which would be great for the whiteboard.

Both require enterprise approval. The Swift compiles and I can fill in the little blurb explaining why I want to use the camera. Without that approval the [camera provider](https://developer.apple.com/documentation/arkit/cameraframeprovider) won't give me a single frame to read.

What surprised me was [barcode detection](https://developer.apple.com/documentation/arkit/barcodedetectionprovider).

If I turned my house into an escape room, I could stick a QR code on the fridge and have a clue pop up next to it when you found it. Apple can read the code for me and tell me what it says and where it is. My app never needs a picture of the kitchen.

I need an enterprise licence for that as well.

## What the simulator tells you

Here's the camera check from a test app built with the visionOS 27.3 SDK. It ran in the visionOS 27.0 Simulator.

```swift
import VisionEntitlementServices

let access =
    EnterpriseLicenseDetails.shared

print(access.licenseStatus)
print(access.isApproved(
    for: .mainCameraAccess
))
```

![The test app in the Vision Pro simulator shows a valid licence status and false for all four approvals.](../../assets/images/vision-pro-camera-access/visionos-license.png)
**Figure 1 - A valid licence status with no licence bundled in the app.**

`isApproved` came back as `false` for the main camera, camera regions, barcode detection and passthrough in screen recordings.

![The simulator reports no support for scene reconstruction, image tracking, camera frames or barcode detection, and zero left camera formats.](../../assets/images/vision-pro-camera-access/visionos-support.png)
**Figure 2 - The simulator also reports that it can't build a mesh of the room.**

I'd already seen the mesh app working on a Vision Pro, so that second screenshot tells you more about the simulator than the headset. There was no camera test on the device.

I found the answer in [Apple's documentation](https://developer.apple.com/documentation/visionos/building-spatial-experiences-for-business-apps-with-enterprise-apis).

> If you enrolled as an individual, you can't request an enterprise API license.

## How much is this going to cost me?

Initially I thought I'd need to pay [US$299 a year](https://developer.apple.com/programs/enterprise/) to join the Apple Developer Enterprise Program.

Turns out an organisation on the standard Apple Developer Program can [apply as well](https://developer.apple.com/videos/play/wwdc2026/8004/?time=563). I'd misunderstood what the fee was for. Even the "Development Only" licence requires an organisation, so there isn't a membership I can buy as an individual that'd let me try this.

Apple has to approve the business use and [limits distribution to private business apps](https://developer.apple.com/documentation/visionos/building-spatial-experiences-for-business-apps-with-enterprise-apis). Even with approval I couldn't put it on the App Store for the bloke sitting next to me in my Japanese class.

## What about privacy?

It'd be pretty easy to forget I'd left an app running while I wandered around the house. I can appreciate why Apple would be wary of giving it a live video feed.

That's why I quite like the way the QR code API works. If my app only needs to know what's written on a whiteboard, I'd be quite happy for visionOS to read it for me too.

I suspect it'd be a fair bit of work to review what each app does with the camera feed. What I struggle to understand is why I can't try the idea out at home, long before there's anything to submit to the App Store.

I'd have happily spent a weekend playing around with the camera, even if all I learnt was that my idea didn't work particularly well. I wonder how many other people have an idea for a Vision Pro app and get about as far as I did.

I ended up looking at how much it'd cost me to buy a [Meta Quest 3 or 3S](https://developers.meta.com/vr/documentation/unity/unity-pca-overview/), because I can ask for camera access on either of those.

That's the bit I find a little sad. I already own the headset I want to build this for.

<style>
  .contentContainer img { height: auto; }
  .contentContainer pre.astro-code { padding: 0.75rem; white-space: pre-wrap; overflow-wrap: anywhere; font-size: clamp(0.75rem, 3.5vw, 1rem); border-radius: var(--border-radius); }
  .contentContainer pre.astro-code code { padding: 0; background: transparent; }
  .contentContainer pre.astro-code span { font-family: var(--fira-code); }
</style>
