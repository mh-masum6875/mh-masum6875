<div align="center">

<img src="assets/banner.svg" alt="Maidul Hasan Masum, AI engineer and computer vision researcher" width="100%">

<br>

I build computer vision systems that run on live camera feeds, and I research how to make detection models small enough for devices with very little memory and power.

[![Portfolio](https://img.shields.io/badge/Portfolio-mhmasum.dev-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mhmasum.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mhmasum6875-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mhmasum6875)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Publications-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=vjshqTUAAAAJ&hl=en)
[![Email](https://img.shields.io/badge/Email-mhmasum6875@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mhmasum6875@gmail.com)

</div>

## At a glance

| | |
| --- | --- |
| **Industry** | AI Algorithm Engineer at Graymatics, Singapore, since September 2023. Production computer vision on live camera streams. |
| **Research** | Fully funded Graduate Research Assistant at Universiti Malaya (MSc by research, thesis submitted). Focus: efficient detection for edge devices. |
| **Publications** | First author of a review paper in **IEEE Sensors Journal** (2025). Four papers published, two accepted, three under review. |
| **Open source** | 49 pull requests merged into 13 computer vision projects, including OpenCV, Pillow, Ultralytics, SAHI and Roboflow's libraries. |
| **Recognition** | Best Undergraduate Research Award, Dean's Award, First Class Honours (CGPA 3.70 out of 4.00). |
| **Teaching** | Former English tutor at EF English Academy. Teaching assistant at UTM. |

## Open-source contributions

I fix bugs in the tools computer vision teams use every day. 49 of my pull requests have been merged into 13 projects so far. Most are bug fixes that come with a regression test.

| Project | Merged | What I worked on |
| --- | --- | --- |
| [SAHI](https://github.com/obss/sahi) | [15](https://github.com/obss/sahi/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Mask and box handling, image loading, YOLO and COCO export, non-ASCII paths on Windows |
| [Supervision](https://github.com/roboflow/supervision) | [10](https://github.com/roboflow/supervision/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Annotators on images with an alpha channel, file reading, type-checked tests |
| [RF-DETR](https://github.com/roboflow/rf-detr) | [5](https://github.com/roboflow/rf-detr/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Augmentation limits, COCO evaluation and training plots on non-UTF-8 systems |
| [OpenCV](https://github.com/opencv/opencv) | [3](https://github.com/opencv/opencv/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Python documentation for highgui and drawing functions |
| [docTR](https://github.com/mindee/doctr) | [3](https://github.com/mindee/doctr/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Box scaling per page, preprocessing padding, NMS input in the artefact detector |
| [Weighted-Boxes-Fusion](https://github.com/ZFTurbo/Weighted-Boxes-Fusion) | [3](https://github.com/ZFTurbo/Weighted-Boxes-Fusion/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | NMS and Soft-NMS results |
| [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) | [2](https://github.com/ultralytics/ultralytics/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Reading source manifests as UTF-8, optimizer docs |
| [Trackers](https://github.com/roboflow/trackers) | [2](https://github.com/roboflow/trackers/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | MOT sequence discovery, non-ASCII image paths on Windows |
| [Inference](https://github.com/roboflow/inference) | [2](https://github.com/roboflow/inference/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged) | Mask resizing order, cache class naming |
| [YOLOv5](https://github.com/ultralytics/yolov5), [Pillow](https://github.com/python-pillow/Pillow), [Kornia](https://github.com/kornia/kornia), [CVAT](https://github.com/cvat-ai/cvat) | 1 each | Fixes and documentation |

The full list is [here](https://github.com/pulls?q=is%3Apr+author%3Amh-masum6875+is%3Amerged+-user%3Amh-masum6875).

## Research

| Project | What it does | Approach |
| --- | --- | --- |
| [**LightYolo-SSO**](https://github.com/mh-masum6875/LightYolo-SSO) | An object detector for wireless sensor nodes. The architecture was found with Sperm Swarm Optimization instead of by shrinking an existing model. | Architecture search that scores accuracy, FLOPs, size and speed together |
| [**Adaptive LightYolo-SSO**](https://github.com/mh-masum6875/Adaptive-LightYolo-SSO) | The same detector with early exits, so easy inputs skip most of the network. | Confident samples leave early and skip most of the computation |

## Projects

- [**CV Test Bench**](https://github.com/mh-masum6875/cv-test-bench): a web app for testing vision models on RTSP streams and video, with tracking, zones and alert rules. [Live demo](https://mhmasum.dev/cv-test-bench/).
- [**yolo-dataset-audit**](https://github.com/mh-masum6875/yolo-dataset-audit): a command-line check for YOLO datasets that finds label errors and images shared between train and val.
- [**Vision Field Notes**](https://blog.mhmasum.dev/): my blog on practical computer vision and edge AI.

## Selected publications

- **Toward Efficient and Accurate Anomaly Detection in Wireless Sensor Networks: A Review.** *IEEE Sensors Journal*, 2025. First author. [DOI](https://doi.org/10.1109/JSEN.2025.3618906)
- **Critical Review on Resource Scheduling in IaaS Clouds.** *The Journal of Engineering* (IET and Wiley), 2024. [DOI](https://doi.org/10.1049/tje2.12420)
- **Factors Influencing the Adoption of IoT for E-Learning in Higher Educational Institutes in Developing Countries.** *Frontiers in Psychology*, 2022. [DOI](https://doi.org/10.3389/fpsyg.2022.915596)
- **Edge AI-Driven Wireless Vision Sensor Networks for Collaborative Robotic Perception.** INTRAC 2025, Springer. Accepted, first author.

The full list is on [Google Scholar](https://scholar.google.com/citations?user=vjshqTUAAAAJ&hl=en), and the papers under review are on my [portfolio](https://mhmasum.dev/#publications).

## Experience

| Role | Where | When |
| --- | --- | --- |
| AI Algorithm Engineer | Graymatics, Singapore | Sep 2023 to present |
| Graduate Research Assistant | Universiti Malaya | Oct 2024 to present |
| Research Assistant | Universiti Teknologi Malaysia | Aug 2020 to Sep 2023 |
| AI Research and Development Intern | Maybank | Sep 2022 to Feb 2023 |
| AI Development Intern | proceedit Trading (Expertel), remote | Jan to Aug 2022 |

## Skills

**Computer vision and ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Deployment**
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/Triton-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

## Work with me

Outside my job and research I take a small number of computer vision projects for small teams and agencies. The jobs I take most often:

- YOLO fine-tune and TensorRT export, about 5 working days
- Latency and accuracy audit of a detection pipeline, about 3 working days
- Dataset and evaluation check, about 2 working days
- Custom models and full camera pipelines, scoped after a call

The details are on my [portfolio](https://mhmasum.dev/#work). Prices are on request.

## Get in touch

I'm open to project work and research collaborations. Email me at [mhmasum6875@gmail.com](mailto:mhmasum6875@gmail.com), find me on [LinkedIn](https://www.linkedin.com/in/mhmasum6875), or read more at [mhmasum.dev](https://mhmasum.dev).
