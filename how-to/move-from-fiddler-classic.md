---
layout: page
howto: true
order: 8
title: How to move your team from Fiddler Classic to VioLens
seo_title: "Fiddler Classic Team Migration Checklist · VioLens"
description: "A checklist for moving a team off Fiddler Classic: take stock of shared SAZ files, CustomRules.js, AutoResponder rules and extensions, run a pilot, test, and roll out VioLens."
summary: "A checklist for moving a team off Fiddler Classic: what to inventory, what carries over and what to check first."
faq:
  - q: Does my team have to stop using Fiddler Classic?
    a: |
      That depends on how you use it, and I'm not a lawyer. Progress's page on [Fiddler Classic commercial use](https://www.telerik.com/fiddler/fiddler-classic/commercial-use) says work, business, customer support, QA and production troubleshooting count as commercial use. It says commercial users must move to Fiddler Everywhere or stop using Fiddler Classic for those purposes, and it gave September 17, 2026 as the transition deadline. Check the license terms and ask whoever handles software licensing where you work.
  - q: Can we keep our .saz files?
    a: |
      Yes. VioLens opens SAZ files saved by Fiddler Classic with **File > Open SAZ**, and saves them with **File > Save SAZ**. Nothing has to be converted first.
  - q: Will our CustomRules.js still work?
    a: |
      Most of it should. VioLens runs FiddlerScript's `OnBeforeRequest` and `OnBeforeResponse`, the Rules menu, context-menu actions and extra columns. Load the file from **Tools > FiddlerScript** and read the status line, which lists what it found or shows the error. A script that depends on something only Windows has, or on a part of Fiddler's scripting that VioLens doesn't have, may need changes.
  - q: Can I deploy VioLens to many computers?
    a: |
      Yes. There's a Windows installer, and administrators can set or lock VioLens's settings for everyone on a machine with Group Policy or Intune. The [User Guide](/guide/#settings-set-by-your-organization) explains how.
  - q: What can't VioLens do yet?
    a: |
      It doesn't support SOCKS upstream proxies, Digest proxy sign-in or HTTP/3, and it sends one client certificate at a time. Fiddler Classic extensions have to be rebuilt from their source. The Mac and Linux versions have had less use than the Windows one. The [Download page](/download/#whats-not-there-yet) has the full list.
---

# How to move your team from Fiddler Classic to VioLens

<p class="lede">If your team uses Fiddler Classic at work, its license change means a decision. VioLens is a free, open source debugging proxy that opens the same SAZ files and runs the same FiddlerScript. This is a checklist for moving a team over without losing your saved captures and rules.</p>

<div class="callout" markdown="1">
Moving on your own? The [Fiddler Classic alternative]({{ '/fiddler-classic-alternative/' | relative_url }}) page has the license background, a feature table and the switching steps for one computer. This page is only for teams that share captures, scripts and rules.
</div>

## 1. Decide whether you need to move

Fiddler Classic's license now allows non-commercial use only. [What changed, and your options]({{ '/fiddler-classic-alternative/#what-changed-with-fiddler-classic' | relative_url }}) are on the main page, and the first question below covers who counts as a commercial user. Bring the decision to whoever handles software licensing where you work.

## 2. Take stock of what you use

Before you change anything, write down what your team depends on. The common things are:

- **Saved captures:** `.saz` files in shared folders, bug reports or ticket attachments.
- **A shared `CustomRules.js`**, usually at `Documents\Fiddler2\Scripts\CustomRules.js`.
- **AutoResponder rules** that mock services or redirect traffic.
- **Extensions**, and which ones people actually use.
- **FiddlerCap**, sent to customers to record a problem.
- **ExecAction.exe** in build or test scripts.

## 3. Pilot with one person

Pick someone who uses most of that list. Have them follow the [switching steps]({{ '/fiddler-classic-alternative/#moving-from-fiddler-classic-to-violens' | relative_url }}) to install VioLens and trust its certificate. The rest of this page is about what's different for a team.

## 4. Carry things over

| What you have | What to do in VioLens |
|---|---|
| `.saz` files | **File > Open SAZ**. Nothing to convert. [More on SAZ files]({{ '/how-to/open-saz-files/' | relative_url }}) |
| `CustomRules.js` | **Tools > FiddlerScript**, **Browse**, **Load**. Read the status line for handlers found or errors |
| AutoResponder rules | **Tools > AutoResponder**. The match and action syntax is the same, but VioLens doesn't import Fiddler's saved rule files, so add the rules again |
| Extensions | Rebuild from source, usually with small changes. The [User Guide]({{ '/guide/' | relative_url }}#extensions) explains how |
| FiddlerCap | [VioLens Capture]({{ '/how-to/get-a-capture-from-a-customer/' | relative_url }}), a one-window app. It's packaged for Windows only so far |
| ExecAction.exe | `violens-exec`, which sends the same kinds of commands from scripts |
| Phones and tablets | **Allow remote computers to connect**, then install the certificate from `http://violens/`. [Walkthrough]({{ '/how-to/debug-iphone-android-traffic/' | relative_url }}) |

## 5. Test what matters most

Don't judge the move by a quick look at one site. Run the checks your team relies on:

1. Open three or four old `.saz` files, including a large one and one with HTTP/2 traffic.
2. Load the shared `CustomRules.js` and confirm each rule you use still fires.
3. Replay a real request with Composer or **R** and compare the response.
4. Capture the app you work on, over HTTPS, and check that its traffic shows up.
5. Look at the list of [things VioLens doesn't do yet]({{ '/download/#whats-not-there-yet' | relative_url }}) against your needs, such as SOCKS proxies or HTTP/3.

If something doesn't work, [tell me in Discussions]({{ site.repository_url }}/discussions). That's how I decide what to build next.

## 6. Roll it out

Once the pilot works, share the installer and your `CustomRules.js`. For managed computers, administrators can set or lock VioLens's settings with Group Policy or Intune. When people have moved, remove Fiddler's root certificate from their computers and uninstall Fiddler Classic.

## Questions

{% include faq.html %}

<div class="related" markdown="1">
**Related:** [A free Fiddler Classic alternative]({{ '/fiddler-classic-alternative/' | relative_url }}) · [Open SAZ files]({{ '/how-to/open-saz-files/' | relative_url }})
</div>
