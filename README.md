<p align="center">
  <img src="images/icon.png" width="128" height="128" alt="ComplianceKit app icon">
</p>

<h1 align="center">ComplianceKit</h1>

<p align="center">
  <strong>Security guidance. Ready to make yours.</strong><br>
  Customize NIST’s macOS and Linux security baselines, rule by rule, in a fast, native app.<br>
  For Mac, iPhone, iPad and Apple Vision Pro.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6842030660">App Store</a> ·
  <a href="https://emkinter.github.io/ComplianceKitApp/">Website</a> ·
  <a href="https://emkinter.github.io/ComplianceKitApp/whats-new.html">What’s New</a> ·
  <a href="https://emkinter.github.io/ComplianceKitApp/support.html">Support</a> ·
  <a href="https://emkinter.github.io/ComplianceKitApp/reference-links.html">Reference Links</a> ·
  <a href="https://emkinter.github.io/ComplianceKitApp/privacy.html">Privacy Policy</a> ·
  <a href="https://emkinter.github.io/ComplianceKitApp/support.html#sources">Sources and Attribution</a>
</p>

## Download

| Platform | App Store |
| --- | --- |
| iPhone and iPad | [ComplianceKit for iOS and iPadOS](https://apps.apple.com/app/id6842030660?platform=iphone) |
| Mac | [ComplianceKit for macOS](https://apps.apple.com/app/id6842030660?platform=mac) |
| Apple Vision Pro | [ComplianceKit for visionOS](https://apps.apple.com/app/id6842030660?platform=vision) |

One purchase covers every platform: download ComplianceKit on each of your devices with the same Apple Account.

---

## Overview

ComplianceKit brings NIST’s [macOS Security Compliance Project (mSCP)](https://github.com/usnistgov/macos_security) and [Linux Security Compliance Project (LSCP)](https://github.com/usnistgov/linux_security) together in one app for IT administrators and security teams. It’s fast and native on Mac, iPhone, iPad and Apple Vision Pro, and keeps everything available offline. Customize every rule, set your organization’s values, build personas for each operating system release, and generate everything you deploy from whichever device you’re on.

<p align="center">
  <img src="images/01-browse-baselines.jpg" width="180" alt="Baselines for macOS 27 Golden Gate">
  <img src="images/02-tailored-rules.jpg" width="180" alt="A rule list with a tailored rule highlighted">
  <img src="images/03-tailor-rule.jpg" width="180" alt="A rule set to Document Only with an approval note">
  <img src="images/04-generate.jpg" width="180" alt="Artifacts ready to export">
  <img src="images/05-search.jpg" width="180" alt="Search results with baselines and rules">
</p>

## Features

### Explore the guidance
- Download the latest stable mSCP release and Linux rules for Ubuntu and Red Hat straight from NIST; everything stays available offline
- Open any other repository whose rules use the mSCP 2.0 format
- Baselines such as NIST 800-53, CIS Benchmarks, DISA STIG, CNSSI-1253 and CMMC for macOS, iOS and iPadOS, visionOS, Ubuntu and Red Hat
- Pick an operating system and release to see exactly the baselines and rules that apply, and what changed since the previous release
- One search finds baselines, rules and personas across the library, including CCE, 800-53, STIG and CIS references

### Tailor with personas
- The original guidance stays untouched; tailor it in personas for each release, which can inherit from one another
- Enforce, document only or exclude each rule, exempt devices, and record the reason and approval for every change
- Set organization-defined values, edit rule text, and add custom rules or rules from other baselines
- Conflicting rules, such as two rules setting the same profile value, are caught before export

### Reference links
- References such as NIST 800-53 controls and CCIs, and framework tags, open their web pages
- Administrators can change every link with `defaults` or a configuration profile on the Mac, or MDM managed app configuration on iPhone, iPad and Apple Vision Pro; see [Configuring Reference Links](https://emkinter.github.io/ComplianceKitApp/reference-links.html)

### Generate and export
- Configuration profiles, Declarative Device Management declarations, compliance and restore scripts, guidance in Markdown, HTML and PDF, an Excel workbook and a manifest
- Inspect every file before saving; each version of your artifacts gets its own folder
- On the Mac: save to `~/ComplianceKit`, sign profiles with a keychain certificate, and check this Mac against a baseline with its read-only checks

### Publish to GitHub
- Optionally publish artifacts and customizations to your own GitHub repository, public or private, and release them with one version tag
- Off until you turn it on in Repository Settings; you can generate and save artifacts without it

### Shortcuts, Siri and Spotlight
- Shortcuts actions generate artifacts with a persona’s tailoring, publish them, search the library, summarize tailoring, and open baselines and rules; on the Mac, one checks this Mac against a baseline
- Find baselines and rules in Spotlight, and open them in the app

See [What’s New](https://emkinter.github.io/ComplianceKitApp/whats-new.html) for which features are in the current beta.

## Pages

| Page | Description |
| --- | --- |
| [Website](https://emkinter.github.io/ComplianceKitApp/) | Introduction to the app, screenshots and features ([index.html](index.html)) |
| [What’s New](https://emkinter.github.io/ComplianceKitApp/whats-new.html) | New features in the current and next beta ([whats-new.html](whats-new.html)) |
| [Support](https://emkinter.github.io/ComplianceKitApp/support.html) | Getting started, frequently asked questions and contact ([support.html](support.html)) |
| [Sources and Attribution](https://emkinter.github.io/ComplianceKitApp/support.html#sources) | The NIST projects ComplianceKit is built on, and their licenses |
| [Configuring Reference Links](https://emkinter.github.io/ComplianceKitApp/reference-links.html) | How reference and tag links work, and how to change them with `defaults`, configuration profiles and MDM managed app configuration ([reference-links.html](reference-links.html)) |
| [Privacy Policy](https://emkinter.github.io/ComplianceKitApp/privacy.html) | ComplianceKit doesn’t collect, track or share any data ([privacy.html](privacy.html)) |

## Support

Questions, bug reports and feature requests: [ekkehard@mac.com](mailto:ekkehard@mac.com?subject=ComplianceKit%20Support). See the [Support page](https://emkinter.github.io/ComplianceKitApp/support.html) for answers to common questions.

## Other mSCP tools

ComplianceKit is one of several ways to work with mSCP guidance. These apps are other choices:

- [M.A.C.E. (macOS Advanced Compliance Editor)](https://github.com/MACE-App/MACE): a native Mac app to create, customize, audit and export mSCP baselines
- [Jamf Compliance Editor](https://github.com/Jamf-Concepts/jamf-compliance-editor): a free Mac app from Jamf Concepts to establish and manage compliance baselines for Apple devices, designed for use with Jamf Pro

ComplianceKit is not affiliated with either project.

## Sources and attribution

ComplianceKit downloads, displays and helps you tailor content from two open-source projects led by the National Institute of Standards and Technology (NIST):

- **macOS Security Compliance Project**: [github.com/usnistgov/macos_security](https://github.com/usnistgov/macos_security). Includes contributions from the United States Government, members of the public, and Apple Inc.
- **Linux Security Compliance Project**: [github.com/usnistgov/linux_security](https://github.com/usnistgov/linux_security). Includes contributions from the United States Government and members of the public.

Both are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), except as otherwise noted in each project. Tailoring in ComplianceKit changes this content; see [Sources and Attribution](https://emkinter.github.io/ComplianceKitApp/support.html#sources) for details.

ComplianceKit is an independent tool and is not affiliated with, sponsored by or endorsed by NIST, the United States Government or Apple Inc. A tailored baseline is not a certification of compliance.

## About this repository

This repository hosts the ComplianceKit website with GitHub Pages. The app’s source code isn’t included.

© 2026 Ekkehard Koch
