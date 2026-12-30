---
title: "VyOS firewall: LLM based anomaly sensor" 
description: "VyOS firewall always-on firewall log anomaly sensor and LLM analytics loop "
---

## HA Always-on firewall log anomaly sensor
![abot_processing_pipeline](https://lh3.googleusercontent.com/d/1YSeHKWZcangS-yUZtxVHuhe8k7yUj1qZ)

The ONLY way to defend against LLM-assisted attacks is to burn some tokens on defence. The following blueprint uses VyOS as an always-on firewall log anomaly sensor and LLM analytics loop. This design was born out of severe pain at the end of 2026, when 1000+ CVEs were dropped regularly. I had the option to shut down my OpenStack, Kubernetes, Slurm-based infrastructure for the holiday or hire an LLM to do my job.

The basic idea is quite simple. Only you, as a network engineer, know how your traffic should be filtered. By providing this information to a bot in the form of firewall-blocking logs, you essentially give it operating parameters without prompting.  
The firewall logs are far too fast for an LLM to perform naive processing, but they are fast enough for slow post-processing to propose a list of abusers. The majority of logs go through a fast-path scoring process that is fully deterministic and does not need an LLM to be available. So preexisting static firewall rules get reinforcement. 
Most attackers try many different things. By doing so, they are blocked by the firewall and noticed by the LLM. And even if the first break-in was successful, the hacked machine rarely goes silent. If it starts to show up in an unhealthy way, it will be cut off from the network like cancer.
In the VyOS realm, blocking must occur in the prerouting chain to avoid blowing up conntrack, since if something is blocked, it usually tries faster.

## Sources
- [Sites down over the holidays because of a cyberattack](https://www.adriankrebs.ch/blog/holiday-shutdowns/)
- [Tool source](https://github.com/AdrianKrebs/holiday-shutdowns)
---

*This saved you a night? I do this for a living: [info@wirt.ee](mailto:info@wirt.ee).*
