# Hi, I'm Luca Putzu

Computer Engineering student (B.Sc., expected March 2027) focusing on **Edge AI, AIoT, and applied Machine Learning** for real-world physical systems.

Before moving into engineering, I spent two years working on the project design and management side of **EU-funded R&I projects** (Horizon 2020, FP7/ARTEMIS/ENIAC) in Brussels and at the **Leitat Technological Center** in Barcelona, where I followed ICT initiatives on networked embedded systems, sensor networks, and decision support (such as *DEMANES* and *ESEE*). Today, I am approaching those same domains from the engineering side.

---

### What I'm Building Right Now

#### 1. End-to-End AIoT Anomaly Detection System *(B.Sc. Thesis — in progress, public repo in March 2027)*
A modular edge monitoring platform designed to compare anomaly detection models under real hardware constraints:
- **Sensing & Firmware:** ESP32-S3 node (`C++` / PlatformIO) reading environmental sensors (`BME688`, `SCD41`) over I²C and publishing telemetry via **MQTT**.
- **Edge Gateway:** Raspberry Pi 3B+ running Mosquitto and a `systemd` inference service, with time-series storage/visualization (InfluxDB, Grafana) and Telegram alerting.
- **ML Core & Rigorous Evaluation:** Unified interface comparing four unsupervised/semi-supervised models — **Isolation Forest, LOF, One-Class SVM, and an LSTM encoder-decoder** (exported for edge inference) — evaluated with strict temporal splits, ground truth, and **no point adjustment**, alongside practical edge metrics (false alarms/day, RAM footprint, inference latency).
- **Two Use Cases:** Predictive maintenance on the public **MetroPT-3** railway air compressor dataset (real documented air leaks) and live home environmental monitoring with annotated anomalies.

#### 2. Pure Python FSM & Regex Engine *(CS50P Final Project — upcoming)*
A deterministic, from-scratch implementation of a minimal regular expression engine (`parser → Thompson NFA → DFA → minimized DFA`) tested with `pytest` and property-based testing (`Hypothesis`), focused on clean abstractions and software engineering fundamentals.

---

### Technical Stack

- **Languages:** Python, Java, C / C++ (embedded)
- **Embedded & IoT:** ESP32-S3, PlatformIO, Raspberry Pi (Embedded Linux, `systemd`), MQTT (Mosquitto), I²C sensors
- **Machine Learning & Data:** `scikit-learn`, Keras, LiteRT / ONNX Runtime, NumPy, pandas
- **Engineering & Verification:** `pytest`, Git, Linux CLI, InfluxDB, Grafana

---

### Direction & Interests

- **Domains:** Predictive maintenance, environmental monitoring, smart grids, and health/assistive technologies (civil applications).
- **Next steps (2027):** Completing my B.Sc. in March 2027, starting an **M.Sc. in Computer Engineering (Machine Learning)**, and expanding my thesis platform with Docker, FastAPI, and **MCP (Model Context Protocol)** integrations.
- **Background bonus:** Previous Bachelor's degree in Political Science (European Studies, Roma Tre University), followed by two years in EU project design (Brussels and Leitat Technological Center) before enrolling in Computer Engineering. Comfortable with EU R&I ecosystems (Horizon Europe, work packages, deliverables, technical documentation in English).

---

### Get in Touch

- **Location:** Rome, Italy (open to hybrid/remote and international collaboration)
- **LinkedIn:** [linkedin.com/in/putzuluca](https://www.linkedin.com/in/putzuluca/)
- **Email:** [luc.putzu@gmail.com](mailto:luc.putzu@gmail.com)