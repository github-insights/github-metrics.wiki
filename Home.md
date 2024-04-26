Welcome to the github-metrics wiki!

# Introduction

Have you ever had to view multiple Github actions at the same time over multiple projects? Github Metrics allows you to collect data from mulitple repositories into a single point of truth giving you insights into, workflow run results, run times, total count metrics and much more.


## Architecture Overview
Before diving into the details of the architecture here is a quick overview of the current architecture. This drawing omits some details of the actual architecture but is still correct for the most part. 

If not already clear from the drawing the general gist of it is the following. In the `domain` module a few different schedulers are defined. These schedulers call the the `github-adapter` through a caching layer and then export that data to `prometheus-exporter`. Both of these interactions between modules are managed through dependency injections allowing easy swapping of implementations. Additionally this is also true for the scheduling system.

![image](https://github.com/github-insights/github-metrics/assets/57358338/39585323-3ad1-41a8-a979-63061c67092d)
