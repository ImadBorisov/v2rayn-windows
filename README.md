<h1 align="center">V2rayn Windows - Desktop Proxy Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>V2rayn Windows, v2rayN client, Xray proxy, Windows routing, proxy manager</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="V2rayn Windows on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Download Button</h2>

<p align="center">
  <a href="https://imadborisov.github.io/v2rayn-windows/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A systems administrator at a small managed services provider, using V2rayn Windows for just over two years to keep client traffic routed through regional V2Ray and Xray servers during remote support sessions.

## Opening question

> Q: What does a typical day with V2rayn Windows actually look like?
​
Most mornings start by glancing at the server list in the main window and switching the active profile to whichever node is closest to the client I'm supporting. The system proxy toggle is the part I touch constantly, since I flip it off for local admin work and back on for anything crossing a border.

## On the workflow

> Q: How do you start a session in V2rayn Windows?

I import the subscription or paste the server config into the Server List, run a latency test on the group, then sort by result and pick the lowest. That takes about a minute, and onboarding a new client subscription is just another import plus a subscription group.

> Q: What do you lean on in the middle of a working session?

The routing rules. I keep a custom rule set so internal subnets and the client's own office IPs bypass the proxy entirely, while everything else goes through the selected node. The log panel sits open on the second monitor so I can confirm which connections are being routed where.

> Q: How do you wrap up or hand something off?

I export the configuration as a JSON backup, note which server group and routing set were active, and drop the file into the client's documentation folder. The system proxy gets switched off before I disconnect from the session so I don't leave the machine pointing at a node I stopped.
​
## Hot takes

| Topic | Hot take |
|---|---|
| System proxy | Best kept at defaults |
| Subscription groups | Worth learning early |
| Latency test | Overrated, pick by reliability instead |
| Custom routing rules | The real reason to use it |
| Auto select | Fine in the morning, never trust it at 4pm |

## Closing question

> Q: What would you tell someone starting with V2rayn Windows today?

Set up your own routing rules before you touch anything else. A clean bypass list for local addresses and private ranges saves hours of confusion later, and it makes every future server switch feel deliberate instead of a guess.

## Notes

V2rayn Windows is a Windows client for the open source V2Ray and Xray projects. V2Ray and Xray are maintained by their respective upstream projects, not by this page. Interface behavior can change between releases.

<!-- m:7780772bbd -->
