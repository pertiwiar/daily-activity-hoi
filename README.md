# Hierarchical Skeleton-Based Recognition of Daily Activities and Hand–Object Interaction

**Project page:** https://pertiwiar.github.io/daily-activity-hoi/

A single ZED 2 stereo camera mounted on a wall 2.24 m above the floor and an NVIDIA Jetson Orin Nano recognize postures, walking with step
counts, and hand–object interaction in a home. Triggers computed from the 3D BODY_38 skeleton switch between specialized
models according to the current activity:

| Activity | Model |
|---|---|
| Postures (standing, sitting, squatting, bending, lying, …) | ST-GCN |
| Walking, step counting and distance | Temporal convolutional network (TCN) |
| Reaching, grasping and releasing a known object | Multilayer GRU (MGRU) |

Each component is compared with a rule-based method and a second learning model, with one subject held out for validation.

## ROS 2 integration
The recognizer is Subsystem 2 of a team system and publishes on ROS 2 Humble:

| Topic | Content |
|---|---|
| `/human_state` | posture, position (pelvis point), heading, step count and step length (TCN) |
| `/hoi` | hand–object interaction (MGRU): interaction phase, object, hand distance (cm) |
| `/kamera/rgb/compressed` | camera image (JPEG) for ambiguous questions |
| `/kamera/anotasi/compressed` | camera image with the body skeleton, for display |

`/human_state` and `/hoi` are JSON strings (`std_msgs/String`, about 10 Hz); the camera topics are `sensor_msgs/CompressedImage`.
`/hoi` and both camera topics are enabled in the team integration copy.

## Authors
Pertiwi Susliani Arnoldus, Mohamad Yani, Eka Sari Oktarina, Sisilia Nona Tamara, Aprilia Inasensia Moruk — Telkom University Surabaya

## Citation
```bibtex
@unpublished{dailyactivity2026,
  title  = {Hierarchical Skeleton-Based Recognition of Daily Activities and Hand--Object Interaction from a Wall-Mounted Stereo Camera for Assistive Smart Homes},
  author = {Arnoldus, Pertiwi Susliani and Yani, Mohamad and Oktarina, Eka Sari and Tamara, Sisilia Nona and Moruk, Aprilia Inasensia},
  year   = {2026},
  note   = {Manuscript}
}
```

## About this repository
This repository hosts the project page (`index.html`, `static/`) and the code in [`code/`](code/) (the Python programs, trained model weights and evaluation scripts used in the paper; recordings are not included; the complete thesis code will be released separately). See [`code/README.md`](code/README.md) for installation and usage.

© The authors, 2026. All rights reserved.

## License
The source code in this repository (the `code/` folder and the page's HTML/CSS/JavaScript) is released under the [MIT License](LICENSE).

The text, figures, images and videos of the project page and the recorded data are not covered by the MIT License; all rights are reserved by the authors.
ZED SDK and `pyzed` are products of Stereolabs under their own license; install them separately.
