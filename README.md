# Rehan I. Mokashi

**M.Tech (CSE) student and Teaching Assistant at Government College of Engineering, Karad, India**

I work on health signals from wearables, deep learning and LLM security, with a background in embedded systems.

[Email](mailto:rehanmokashi786@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rehan-i-mokashi-7b32472a2/) · [Google Scholar](https://scholar.google.co.in/citations?hl=en&user=Ps-ZfJkAAAAJ) · [ORCID](https://orcid.org/0009-0008-7114-573X) · [Scopus](https://www.scopus.com/authid/detail.uri?authorId=60559933500) · [Portfolio](https://rmokashi01.github.io/rehan-portfolio/) · [LeetCode](https://leetcode.com/u/rmokashi01/)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ppg-breathing-dark.svg">
  <img src="assets/ppg-breathing-light.svg" width="100%" alt="Thirty seconds of a pulse signal from a hospital recording. Below it, the breathing recovered from that signal closely follows the breathing measured at the bedside.">
</picture>

<sub>Real data: 30 seconds of recording 12 from the <a href="https://physionet.org/content/bidmc/1.0.0/">BIDMC dataset</a>, one of the clearest examples, kept out of training. The breathing was recovered by <a href="https://github.com/rmokashi01/BreathScope">BreathScope</a>, my dissertation project.</sub>

## About me

I am in the final year of my M.Tech in Computer Science and Engineering, first in my batch with a CGPA of 8.93. I also run lab sessions as a Teaching Assistant in the Department of Information Technology.

My research has two lines:

- **Health signals from wearables.** A smartwatch or finger clip already records the pulse as an optical signal (PPG). My dissertation recovers breathing from that signal and uses pulse and breathing together to detect stress. My guide is Dr. Sanjeev J. Wagh.
- **Security of large language models.** With a team at RV University, Bengaluru, I built MSPVRF, which protects self-hosted models from prompt injection without retraining them.

My background is in embedded systems: C, Linux and microcontrollers at Emertxe, an internship with Microchip, and robotics with IIT Bombay's e-Yantra programme.

## Research

### [BreathScope](https://github.com/rmokashi01/BreathScope): breathing and stress from a pulse signal

*M.Tech dissertation · Python, PyTorch, NumPy, Streamlit*

- Runs four breathing-extraction methods on the same recording: three published ones and a quality-aware encoder-decoder network that I propose.
- Every learned breathing model is trained on one dataset (BIDMC) and tested on two it has never seen (CapnoBase and WESAD).
- On CapnoBase, the proposed network follows the breathing waveform most closely: median correlation 0.58, against 0.51 and 0.35 for the published methods that give a waveform.
- Stress detection from wrist sensors reaches 90.2% accuracy on WESAD, tested on participants left out of training.
- The repository also reports where it falls short. For breathing rate, a classical method is still more accurate on the windows it answers.

### MSPVRF: a prompt-injection defence for self-hosted LLMs

*Research internship, RV University, Bengaluru · guide: Dr. Sarasvathi V.*

- An input gatekeeper checks each prompt before the model sees it, and an output firewall checks the reply before it reaches the user.
- In our tests, the success rate of indirect prompt injection fell from 37.5% to 0%, with no retraining of the model.
- Presented at ICSISCET 2026, to appear in Springer's Lecture Notes in Networks and Systems.

## Publications

All of these are joint work. Papers where I am the first author are marked.

**Published**

1. **Fuzzy Deep Learning Framework for Efficient Land Cover Classification and Change Detection in Urban Planning Using Satellite Imagery**<br>
   6th International Conference on Intelligent Technologies (CONIT 2026), IEEE Xplore, Scopus-indexed. 96.4% accuracy on EuroSAT. [DOI](https://doi.org/10.1109/CONIT69683.2026.11620656)
2. **Food Waste to Fertilizer: A Systematic Review of Technology-Enabled Rapid Composting** (first author)<br>
   The Indian Journal of Technical Education, vol. 48, special issue 2, December 2025. [Issue PDF, page 299](https://www.ijteonline.in/assets/uploads/issue_pdf/1771004264.pdf)
3. **Bridging the Bench-to-Bedside Gap: External Validation and Refinement of a YOLO-Based System for Brain Tumor Diagnosis in Clinical Practice**<br>
   The Indian Journal of Technical Education, vol. 48, special issue 2, December 2025. [Issue PDF, page 291](https://www.ijteonline.in/assets/uploads/issue_pdf/1771004264.pdf)
4. **ML-Based Fertilizer Recommendation: Predicting Crop Response and Optimizing Fertilizer Type & Dosage with Machine Learning**<br>
   The Indian Journal of Technical Education, vol. 48, special issue 2, December 2025. [Issue PDF, page 1](https://www.ijteonline.in/assets/uploads/issue_pdf/1771004264.pdf) · [Code](https://github.com/rmokashi01/fertilizer-yield-optimization)
5. **Enhancing Railway Line Safety and Accessibility using Machine Learning-based Image Processing**<br>
   GRENZE International Journal of Engineering and Technology, vol. 11, issue 2, 2025, Scopus-indexed. [Abstract](https://thegrenze.com/abstract/journal/6180) · [Code](https://github.com/rmokashi01/iot-ml-railway-crossing-automation)

**Presented, publication in process**

6. **A Multi-Domain Feature Extraction Pipeline for Characterizing Respiratory Rhythm from Real Physiological Signals: Implementation on the BIDMC Dataset**<br>
   5th Congress on Smart Computing Technologies (CSCT 2026), NIT Sikkim. To appear in Springer Smart Innovation, Systems and Technologies.
7. **An Intelligent Hybrid CNN–Fuzzy Framework for Time-Efficient Cloud-Shadow Detection and Land-Cover Classification in Shadow-Affected Sentinel-2 Satellite Data**<br>
   3rd International Conference on Advent Trends in Computational Intelligence and Communication Technologies (ICATCICT 2026), Dubai, hybrid. To be published by Springer.
8. **Defense in Depth for Self-Hosted Large Language Models: A Retraining-Free Input Gatekeeper and Output Firewall Against Prompt Injection**<br>
   8th International Conference on Sustainable and Innovative Solutions for Current Challenges in Engineering and Technology (ICSISCET 2026), MITS Gwalior. To appear in Springer Lecture Notes in Networks and Systems.
9. **Photoplethysmography-Based Stress Detection: A Pipeline-Oriented Review of Signal Quality, Multimodal Fusion, and Cross-Subject Generalization** (first author)<br>
   5th International Conference on Networking, Communication and Computing Technology (NCCT-2026), Hinweis Research.
10. **Predictive Framework for Early Multi-Disease Screening in Smart Healthcare Ecosystem** (first author, Best Research Paper Award)<br>
    International Conference on Recent Trends in Engineering and Technology (ICRTET 2026), D. Y. Patil College of Engineering and Technology, Kolhapur. [Paper](https://github.com/rmokashi01/Smart-Healthcare-Multi-Disease-Prediction)
11. **Machine Learning-Based Prediction of Nanofluid Thermophysical Properties and Heat Transfer Performance**<br>
    International Conference on Recent Trends in Engineering and Technology (ICRTET 2026), D. Y. Patil College of Engineering and Technology, Kolhapur. [Draft](https://drive.google.com/file/d/1hMFBPAtqhbDFnwYw2lLsDsmX707lZZQD/view)

## Projects

| Project | What it does | Built with |
|---|---|---|
| [Railway crossing automation](https://github.com/rmokashi01/iot-ml-railway-crossing-automation) | A Raspberry Pi watches the track through a camera, detects trains and moves the crossing gates with servos | Python, TensorFlow Lite, OpenCV |
| [Fertilizer and yield optimization](https://github.com/rmokashi01/fertilizer-yield-optimization) | Predicts crop yield, then finds the most profitable fertilizer and dose for each plot. R² of 0.874 on Western Maharashtra farm data in the paper; the repository runs on a synthetic sample | Python, LightGBM |
| [AI vision on AMB82-Mini](https://www.linkedin.com/posts/rehan-i-mokashi-7b32472a2_embeddedai-computervision-genai-ugcPost-7390663654351966208-CpkU/) | One button press takes a photo and shows a written description of the scene on a small display | C++, Arduino, Gemini Vision API |
| [NumCraft](https://github.com/rmokashi01/numcraft-cli-tool-c) | Teaches number systems in the terminal, with quizzes, base conversion, two's complement and bitwise operations | C |
| [LSB steganography](https://github.com/rmokashi01/lsb-steganography-c) | Hides a text file inside a BMP image and extracts it again | C |
| [MP3 tag reader and editor](https://github.com/rmokashi01/mp3-tag-reader-editor-c) | Reads and edits ID3v2.3 tags, with a dry-run mode that previews changes | C |
| [Advanced algorithms lab](https://github.com/rmokashi01/ADSA-LAB-CS2111) | 15 experiments, from skip lists and maximum flow to string matching and Huffman coding | C |

## Experience

| Period | Role |
|---|---|
| Aug 2026 – present | **Teaching Assistant**, Department of Information Technology, GCE Karad. Lab sessions and lab manuals for programming, cloud computing and makers space |
| Jun – Jul 2026 | **Research Intern**, School of Computer Science and Engineering, RV University, Bengaluru. LLM security |
| Mar 2025 – Apr 2026 | **Embedded Systems Trainee**, Emertxe, Bengaluru. Linux, advanced C, data structures, C++, microcontrollers and embedded Linux on ARM ([certificate](https://certificate.emertxe.com/?id=25008_030)) |
| Nov 2024 – Mar 2025 | **Virtual Intern, Embedded Systems**, Microchip Technology. BLE, 8-bit microcontrollers and dsPIC motor control |
| Oct 2023 – Nov 2024 | **Robotics and Embedded Intern**, e-Yantra, IIT Bombay. Helped run the e-Yantra lab at ADCET, held workshops and mentored 50+ students |
| Aug – Oct 2023 | **IoT Intern**, Bolt IoT. Sensor logging, threshold alerts and cloud integration |
| May – Jul 2023 | **Software Intern**, Domain Computers, Sangli. Web modules in Flask and MySQL |

## Education

- **M.Tech, Computer Science and Engineering**, Government College of Engineering, Karad, 2025 – 2027 (expected). CGPA 8.93
- **B.Tech, CSE (IoT and Cyber Security including Blockchain Technology)**, Annasaheb Dange College of Engineering and Technology, Ashta, 2022 – 2025. CGPA 8.84
- **Diploma, Computer Engineering**, Sant Gajanan Maharaj Rural Polytechnic, Mahagaon, 2019 – 2022. 83.20%
- **NPTEL courses, IIT Madras:** Introduction to Large Language Models; Research Methodology (Elite)

## Awards and service

- **Best Research Paper Award**, ICRTET 2026, for the multi-disease screening framework ([post](https://www.linkedin.com/posts/rehan-i-mokashi-7b32472a2_icrtet-dyp-2026-activity-7425789791105097728-FwyH))
- **Best Research Paper Award 2024**, Vision for Viksit Bharat, Bharatiya Shikshan Mandal and IIM Jammu, for "Transforming Railway Platforms with IoT Integrations" ([post](https://www.linkedin.com/posts/rehan-i-mokashi-7b32472a2_felicitating-activity-7264145446606901248-7PNK))
- **Top 10 in India**, e-Yantra Lab Setup Initiative hackathon, IIT Bombay, 2024, with the Hospital Helper Robot ([certificate](https://www.linkedin.com/posts/rehan-i-mokashi-7b32472a2_certificates-activity-7192426559159308288-fQlW))
- **First prize, poster presentation**, Cyber YouthCon 2025, GCE Karad, on detecting deepfake video and audio
- **Reviewer**, Asian Journal of Advanced Research and Reports
- **Resource person** for a 15-day workshop on C programming and AI tools, Sanjeevan Engineering and Technology Institute, Panhala

## Skills

**Languages**<br>
![C](https://img.shields.io/badge/C-24292f?logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-24292f?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-24292f?logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-24292f?logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-24292f?logo=javascript&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-24292f?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-24292f?logo=mysql&logoColor=white)

**Machine learning and signals**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-24292f?logo=pytorch&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-24292f?logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-24292f?logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-24292f?logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-24292f?logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-24292f?logo=ultralytics&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-24292f?logo=ollama&logoColor=white)

**Embedded and IoT**<br>
![STM32](https://img.shields.io/badge/STM32-24292f?logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-24292f?logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-24292f?logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-24292f?logo=arduino&logoColor=white)
![PIC and dsPIC](https://img.shields.io/badge/PIC_and_dsPIC-24292f)
![BLE](https://img.shields.io/badge/BLE-24292f?logo=bluetooth&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-24292f?logo=mqtt&logoColor=white)

**Tools**<br>
![Git](https://img.shields.io/badge/Git-24292f?logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-24292f?logo=linux&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-24292f?logo=latex&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-24292f?logo=streamlit&logoColor=white)

## Contact

I am open to research collaborations on wearable sensing, biomedical signals and LLM security. The best way to reach me is [rehanmokashi786@gmail.com](mailto:rehanmokashi786@gmail.com).
