# Blog: Week 1
Subin Santhosh
31/07/2025

## Week 1 Progress
* Joined the DistroTrack-D team with Aditya and Sachin.
* Enrolled in the project and joined the group’s Slack channel.
* Created my personal folder in GitHub and explored how we’ll manage files.
* Scheduled our first group meeting for Friday at 10:30 AM.
* Read the project brief and one research paper related to object tracking.

## Questions for Supervisor Meeting
* Do we need to track people across multiple cameras or just detect them in each one?
* Is it fine to begin testing with only one Pi?
* Where can we get the raspberry pi and camera kit from?
* What exactly is expected in the Week 4 mini-demo?
* Will we get help if we run into issues with hardware setup?

## Learning Plan 
* Set up Raspberry Pi and connect camera module.
* Start testing OpenCV and basic object detection.
* Look into sending detection data to the backend via API.
* Will update the Wiki after the team meeting with roles and progress tomorrow Friday 10.30am.



## Paper Review

I reviewed one of the papers.
Paper: Online clustering-based multi-camera vehicle tracking in scenarios with overlapping FOVs
<aside>
Authors: Elena Luna, Juan C. SanMiguel, Jose M. Martinez, Marcos Escudero Vinolo,

Link: https://doi.org/10.1007/s11042-022-11923-2

Publication: Multimedia Tools and Applications, 2022

</aside>


## Overview
The authors propose a fully online system that processes video streams frame by frame. Using vehicle detection and GPS locations and appearance and features, their method tracks vehicles across multiple cameras in real time. The system has a lower latency than existing methods.

This paper is on online clustering and detection to detection association rather than offline processing. It could help with our tracking architecture. Detection, projection, clustering, temporal linking, we could use the same flow for our Raspberry Pi system.