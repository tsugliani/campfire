---
title: I just wanted a router. It escalated.
url_link: https://www.youtube.com/watch?v=XJ351LOvpf0
tags:
- hardware
- networking
- linux
- homelab
description: "I built an overkill 100Gbps Wi-Fi 7 home router from scratch using an\
  \ NXP LX2160A COM Express Type 7 module, a custom 25Gbps SFP28 carrier board PCB,\
  \ and dual 6GHz wireless cards. I also wrote custom Linux userspace routing software\
  \ with AF_XDP and eBPF to benchmark it against OpenWrt and off-the-shelf routers.\n\
  \nOpen Source Link: https://github.com/dennisss/dacha/blob/master/pkg/net/router/doc/lx2_router/index.md\n\
  \n(technically this router can do 100Gbps switching across multiple SFP ports but\
  \ each SFP port is right now at 25Gbps in one direction)\n\nLinks:\nLearn networking\
  \ from VTubers:    • 【Compsci】What is Ethernet? ✨\nAcer W6x OpenWRT Documentation:\
  \ https://openwrt.org/toh/acer/predator_connect_w6x\nZimaBoard 2: https://shop.zimaspace.com/products/zimaboard2-single-board-server\n\
  Gamers Nexus Video:    • Own Everything & Be Happy, Ep. 1 | DIY Rou...\nMediaTek\
  \ Chip Datasheet: https://cdn.hackaday.io/files/1861277963257568/MT7986A_Datasheet_1.15.pdf\n\
  Linux/CPU C-states Info: https://kernel-internals.org/power/cpuidle/\nRaspberry\
  \ Pi CM5 Datasheet: https://pip-assets.raspberrypi.com/categories/944-raspberry-pi-compute-module-5/documents/RP-008180-DS-8-cm5-datasheet.pdf\n\
  COM Express WiKi: https://en.wikipedia.org/wiki/COM_Express\nNXP LX2160A Documentation:\
  \ https://www.nxp.com/products/LX2160A\nMy SolidRun Board's Documentation: https://dev.solid-run.com/nxp/lx2160a/com-som/lx2160a-com-hardware-user-manual\n\
  WiFi MIMO: https://en.wikipedia.org/wiki/MIMO\nSolidRun Linux Build Scripts: https://github.com/SolidRun/lx2160a_build/tree/develop-upstream\n\
  Eye Diagram WiKi: https://en.wikipedia.org/wiki/Eye_pattern\nDielectric Loss: https://en.wikipedia.org/wiki/Dielectric_loss\n\
  Google Maglev Load Balancer Paper: https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/44824.pdf\n\
  MAC Address Lookup Website: https://maclookup.app/ \nAF_PACKET API: https://man7.org/linux/man-pages/man7/packet.7.html\n\
  AF_XDP API (what I am using): https://docs.ebpf.io/linux/concepts/af_xdp/\nDPDK:\
  \ https://www.dpdk.org/\neBPF: https://docs.ebpf.io/linux/concepts/\nPrioritization\
  \ support in my CPU: https://docs.nxp.com/bundle/LLDPUG_L6.1.36_2.1.0/page/topics/mqprio_qdisc_support.html\n\
  CAKE: https://www.bufferbloat.net/projects/codel/wiki/Cake/\nJeff Geerling Video:\
  \    • This card puts GPS and a tiny OVEN inside  ...\n\nChapters:\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=0s\"\
  \ target=\"_blank\" rel=\"noopener\">0:00</a> - Intro\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=33s\"\
  \ target=\"_blank\" rel=\"noopener\">00:33</a> - Background\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=109s\"\
  \ target=\"_blank\" rel=\"noopener\">01:49</a> - Baseline Measurements\n<a href=\"\
  https://www.youtube.com/watch?v=XJ351LOvpf0&t=361s\" target=\"_blank\" rel=\"noopener\"\
  >06:01</a> - Converting Computers Into Routers\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=572s\"\
  \ target=\"_blank\" rel=\"noopener\">09:32</a> - Choosing a CPU\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=729s\"\
  \ target=\"_blank\" rel=\"noopener\">12:09</a> - Designing a Motherboard\n<a href=\"\
  https://www.youtube.com/watch?v=XJ351LOvpf0&t=878s\" target=\"_blank\" rel=\"noopener\"\
  >14:38</a> - Wiring up Ethernet\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=1203s\"\
  \ target=\"_blank\" rel=\"noopener\">20:03</a> - Building the Motherboard\n<a href=\"\
  https://www.youtube.com/watch?v=XJ351LOvpf0&t=1407s\" target=\"_blank\" rel=\"noopener\"\
  >23:27</a> - Things are gonna get hot\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=1511s\"\
  \ target=\"_blank\" rel=\"noopener\">25:11</a> - Everything about WiFi\n<a href=\"\
  https://www.youtube.com/watch?v=XJ351LOvpf0&t=1901s\" target=\"_blank\" rel=\"noopener\"\
  >31:41</a> - Assembling the Case\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=2033s\"\
  \ target=\"_blank\" rel=\"noopener\">33:53</a> - Installing Linux\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=2108s\"\
  \ target=\"_blank\" rel=\"noopener\">35:08</a> - Pushing 25Gbps is not for the faint\
  \ of heart\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=2287s\" target=\"\
  _blank\" rel=\"noopener\">38:07</a> - Benchmarking\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=2351s\"\
  \ target=\"_blank\" rel=\"noopener\">39:11</a> - Writing Router Software\n<a href=\"\
  https://www.youtube.com/watch?v=XJ351LOvpf0&t=2801s\" target=\"_blank\" rel=\"noopener\"\
  >46:41</a> - Making My Software Faster!\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=3286s\"\
  \ target=\"_blank\" rel=\"noopener\">54:46</a> - You got to have priorities in life\n\
  <a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=3531s\" target=\"_blank\"\
  \ rel=\"noopener\">58:51</a> - Conclusion\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=3556s\"\
  \ target=\"_blank\" rel=\"noopener\">59:16</a> - Extras\n\nCorrections:\n<a href=\"\
  https://www.youtube.com/watch?v=XJ351LOvpf0&t=70s\" target=\"_blank\" rel=\"noopener\"\
  >1:10</a> - This was a poorly worded joke and I don't mean any disrespect towards\
  \ any countries. Compared to many other countries, the percentage of coax connections\
  \ is very high here.\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=1683s\"\
  \ target=\"_blank\" rel=\"noopener\">28:03</a> - There are effectively only 3 useable\
  \ that are non-overlapping.\n<a href=\"https://www.youtube.com/watch?v=XJ351LOvpf0&t=2538s\"\
  \ target=\"_blank\" rel=\"noopener\">42:18</a> - \"192.168.0.300\" is not a valid\
  \ IP address. This is a visualization error."
date: '2026-12-18'
year: 2026
week: 51
comments: []
---
