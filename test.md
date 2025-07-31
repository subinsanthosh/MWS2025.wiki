= Blog: Week 1 =
'''Subin Sonu'''
01/08/2025

== Weekly Outcomes ==
* Joined the DistroTrack-D team with Aditya and Sachin.
* Enrolled in the project and joined the group’s Slack channel.
* Created my personal folder in GitHub and explored how we’ll manage files.
* Scheduled our first group meeting for Friday at 10:30 AM.
* Read the project brief and one research paper related to object tracking.
* Started learning OpenCV and checking if YOLOv5-lite can run well on Raspberry Pi.

== Questions for Supervisor Meeting ==
* Can we use YOLOv5-lite for detection on Raspberry Pi?
* Do we need to track people across multiple cameras or just detect them in each one?
* Is it fine to begin testing with only one Pi?
* What exactly is expected in the Week 4 mini-demo?
* Will we get help if we run into issues with hardware setup?

== Tool Learning Plan ==
* Set up Raspberry Pi and connect camera module.
* Start testing OpenCV and basic object detection.
* Explore lightweight models like YOLOv5-lite.
* Look into sending detection data to the backend (via API).
* Will update the Wiki after the team meeting with roles and progress.




Paper Review
This week, I reviewed one of the most relevant papers in our domain.

Paper: Online clustering-based multi-camera vehicle tracking in scenarios with overlapping FOVs
<aside>
Authors: Elena Luna, Juan C. SanMiguel, José M. Martínez, Marcos Escudero-Viñolo

Link: https://doi.org/10.1007/s11042-022-11923-2

Publication: Multimedia Tools and Applications, 2022

</aside>
1.1 Research Question
How can we achieve low-latency, real-time multi-camera vehicle tracking in traffic intersections with overlapping fields of view—without requiring offline post-processing, predefined motion patterns, or manual annotations?

1.2 Conclusion
The authors propose a fully online pipeline that processes video streams frame-by-frame. Using vehicle detection, GPS-projected locations, appearance features, and agglomerative clustering, their method tracks vehicles across multiple cameras in real-time. The system avoids tracklet generation and post-processing, yet achieves state-of-the-art results in identification F1 score with significantly lower latency than existing methods.

1.3 Application to Project
This paper is highly relevant for our project. Its emphasis on online clustering and detection-to-detection association (rather than tracklet-level or offline processing) could directly influence our tracking architecture. The modular pipeline (detection → projection → clustering → temporal linking) provides a blueprint we could adapt to our Raspberry Pi-based edge system. The occlusion handling strategies, use of calibrated homographies, and the training of robust feature embeddings also give us multiple components to explore and test in our own implementation.