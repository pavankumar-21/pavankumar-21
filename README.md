# 👋 Hi, I'm PavanKumar Ginkala

### 🎓 Mechanical Engineer | M.Eng. Automotive Engineering (Vehicle Electronics) | GenAI, Edge AI & Embedded Systems

---

## 🌟 About Me

I'm a **Mechanical Engineer with a First Class degree** (grade 1.5, German scale) with **hands-on R&D and production experience** in the automotive and manufacturing sectors. I combine that foundation with growing expertise in **vision-language models, GenAI tooling**, edge AI, and hardware-software integration. My background in **3D CAD design, testing methodologies, and prototyping** provides unique perspective for embedded systems development.

**Career Pivot:** Moving from traditional mechanical engineering and manufacturing towards **AI and embedded systems**, where I can merge hardware and shop-floor knowledge with intelligent software solutions.

---

## 💼 Professional Background

### **Mechatronics R&D Intern** (Jun 2023 - Feb 2024)
**TAFE (Tractors and Farm Equipment Limited), Chennai, India**

- Developed 3D CAD models and technical drawings using **PTC Creo** for prototype design and validation
- Collaborated with Mechatronics & Controls engineers on **electromechanical subsystems** and sensor integration
- Implemented **lab-based testing** and validation of embedded control logic in tractor control systems
- Executed functional testing on prototype hardware and documented iterative improvements
- **Key Learning:** Hardware-software integration in automotive applications

### **Graduate Engineer Trainee – Production & Quality Assurance** (Jan 2023 - Jun 2023)
**Sundram Fasteners Ltd (TVS Group), Chennai, India**

- Operated CNC machining lines, monitoring process parameters to hold dimensional tolerances
- Conducted quality inspection with metrology instruments and ultrasonic testing (NDT); documented non-conformances
- Analyzed production data and identified process variability sources
- **Key Learning:** Quality-first mindset, testing methodologies, real-world manufacturing challenges

---

## 🛠️ Current Technical Focus

### **Embedded Systems & Microcontrollers**
- ESP32, Arduino microcontroller programming
- C++ firmware development
- Real-time hardware-software integration
- GPIO, I2C, SPI protocols

### **Edge AI & Machine Learning**
- Edge Impulse platform for ML model training
- TensorFlow Lite model optimization and deployment
- Object detection and classification on constrained devices
- Model quantization for microcontroller deployment

### **IoT & Cloud Integration**
- REST API integration (OpenAI GPT-4o Vision)
- HTTPS/TLS secure communication
- WiFi connectivity (ESP32)
- JSON data handling (ArduinoJson)

### **Hardware Integration**
- Camera modules (OV3660, ESP32-CAM)
- OLED displays (SSD1306, I2C control)
- Sensor integration and interfacing
- LED, buzzer, button control
- Base64 image encoding for transmission

### **Professional Engineering Skills** (From Day Job)
- **CAD Design:** SolidWorks, AutoCAD (certified), PTC Creo
- **FEA & Simulation:** ANSYS, thermal and structural analysis
- **Testing & Metrology:** Functional testing, performance validation, quality inspection
- **Prototyping:** 3D printing, lab fabrication, assembly
- **Documentation:** Technical drawings, test reports, quality procedures

---

## 🧠 AI & Research Projects

### 🚦 **VLM-based Traffic Scenario Analysis** - Group Project, THI (grade 1.0) | Team lead
- Led a team of six: task planning, progress tracking and team meetings
- Preprocessed ROS 2 thermal-camera logs into 1,002 three-second video clips (frame extraction, FFmpeg segmentation)
- Ran **Qwen2-VL-7B** inference with structured JSON prompts, density clustering and a latency study
- Built an **MAE / consistency evaluation** against hand-checked ground truth; QLoRA fine-tuning cut counting error by 65% (0.49 → 0.17)
- Used **GitHub Copilot and Cursor** throughout development

**Tech:** Python, PyTorch, Hugging Face Transformers, FFmpeg, JSON/CSV pipelines

### 📄 **Research Paper: VLM-based Car Counting in Traffic Video** (co-author with supervising professor, manuscript in preparation)
- Carried out all experiments: batch inference with InternVL2.5-8B, GPT-4V and LLaVA-1.6-34B
- Designed the evaluation framework: MAE, RMSE, R², consistency rate, bias, temporal noise index, Bland-Altman analysis
- Built an interactive Chart.js dashboard for results

### 👗 **1-AP Fashion Sense** - AI-assisted web app (private)
- Python Flask app with SQLite wardrobe memory and multi-user profiles
- Developed with **Replit AI** as a coding assistant

---

## 📚 Recent Projects (Self-Directed Learning)

These are independent projects developed during transition to embedded systems:

### 🎯 **EdgeVision Pro** - Object Detection on Microcontroller
**Repository:** [EdgeVision-Pro](https://github.com/pavankumar-21/EdgeVision-Pro)

Practical application of Edge Impulse ML on constrained hardware. Trained and deployed an object detection model on ESP32-CAM to classify colored components in real-time with OLED visualization.

**Technical Approach:**
- Model training using Edge Impulse platform (73 images, 4 classes)
- Real-time inference on ESP32 (15ms per classification)
- OLED display integration for result visualization
- Optimized for memory constraints (4KB peak RAM, 81.4KB flash)

**Why This Project:** Demonstrates ability to bridge mechanical/product knowledge with ML deployment on embedded hardware

**Tech:** Edge Impulse, ESP32, OV3660, SSD1306 OLED, C++

---

### 🤖 **MicroVision AI** - Cloud API on Microcontroller
**Repository:** [MicroVision-AI](https://github.com/pavankumar-21/MicroVision-AI)

Exploration of connecting resource-constrained devices to cloud AI services. ESP32 integration with OpenAI GPT-4o Vision API for intelligent image analysis via serial interface.

**Technical Implementation:**
- HTTPS/TLS secure communication from microcontroller
- JSON serialization for API requests
- Base64 image encoding for transmission
- Secure API key management (secrets.h + .gitignore)
- Error handling and validation

**Why This Project:** Shows understanding of modern IoT patterns: edge device + cloud intelligence

**Tech:** OpenAI GPT-4o, ESP32, HTTPClient, ArduinoJson, HTTPS

---

### 📷 **ESP32-CAM GPT-4o** - Complete IoT Vision System
**Repository:** [ESP32-CAM-GPT4o](https://github.com/pavankumar-21/ESP32-CAM-GPT4o)

End-to-end system integration: hardware input (button + camera) → image processing (Base64) → cloud AI (GPT-4o) → user output (OLED + buzzer).

**System Architecture:**
- Hardware abstraction (button, LED flash, buzzer, camera)
- Image capture and encoding pipeline
- Asynchronous API communication
- Real-time display rendering with text wrapping
- Complete error handling and user feedback

**Why This Project:** Demonstrates full-stack IoT development combining mechanical sensibilities with embedded software

**Tech:** ESP32-CAM, GPT-4o Vision API, Base64, Adafruit Libraries, C++

---

## 🎓 Education

### **M.Eng International Automotive Engineering** (In Progress)
**Technische Hochschule Ingolstadt, Germany** | Started March 2025

**Core Areas:** Automotive systems development, automotive electronics, powertrain, vehicle dynamics

*Current Focus:* Embedded systems, IoT, intelligent vehicle technologies

### **B.Eng Mechanical Engineering** ✅ Completed
**Panimalar Engineering College, Chennai, India** | 2019-2023

**Grade:** 1.5 (German scale), First Class with Distinction

**Relevant Coursework:**
- Finite Element Analysis (FEA)
- CAD/CAM processes
- Mechatronics
- Simulation & Analysis Laboratory
- Additive Manufacturing
- NDT (Non-Destructive Testing) & Evaluation

**Final Year Project:** Solar Air Heater with Modified Absorber
- Designed and fabricated thermal system prototype
- Executed experimental testing campaign (temperature, flow rates, efficiency)
- Applied thermodynamic principles and heat transfer analysis

---

## 🔧 Complete Skill Set

### **Design & Simulation**
```
CAD (3D Modeling)    → SolidWorks | AutoCAD (certified) | PTC Creo
FEA & Simulation     → ANSYS | Structural & Thermal Analysis
Prototyping          → 3D Printing | Lab Fabrication
```

### **Embedded Systems & IoT**
```
Microcontrollers     → ESP32 | Arduino
Programming          → Python | C/C++ | MySQL
Hardware Integration → GPIO | I2C | SPI | Camera | Sensors
```

### **Machine Learning on Edge**
```
ML Platform          → Edge Impulse
Models               → TensorFlow Lite | Object Detection
Optimization         → Quantization | Inference Performance
```

### **Cloud & APIs**
```
APIs                 → OpenAI GPT-4o Vision | REST
Communication        → HTTPS/TLS | JSON | Base64
IoT Platforms        → WiFi Connectivity | MQTT (learning)
```

### **Professional Engineering**
```
Testing              → Functional Testing | Performance Validation | Metrology
Quality              → Quality Inspection | Process Improvement | Documentation
Manufacturing        → CNC Production | Process Parameters | Tolerances
```

### **Development Tools**
```
Version Control      → Git/GitHub
IDEs                 → VS Code | Cursor | Arduino IDE
AI Assistants        → GitHub Copilot | Cursor | Replit AI | ChatGPT | Gemini
Serialization        → JSON | ArduinoJson
Documentation        → Technical Documentation | Professional READMEs
```

### **Languages**
```
English              → C2 (Fluent)
Deutsch              → A2 (Actively improving toward B1)
```

---

## 🌱 Career Transition Story

**From:** Traditional Mechanical Engineering
- 3D CAD design
- Manufacturing and production
- Mechanical testing and validation

**To:** Embedded Systems & IoT
- Microcontroller programming
- Edge AI deployment
- Hardware-software integration

**Why?** During R&D work at TAFE, I became fascinated by how software intelligence could enhance mechanical systems. Now pursuing this passion through structured MSc and self-directed projects.

---

## 🎯 Unique Strengths

### **Hardware-Centric Perspective**
Unlike pure software engineers, I understand:
- Physical constraints and real-world testing
- Manufacturing limitations and tolerances
- Hardware-software integration challenges
- Prototyping and iteration cycles

### **Professional Rigor**
From automotive/manufacturing background:
- Quality-first mindset
- Structured testing and validation
- Technical documentation standards
- Problem-solving with data

### **Full-Stack Thinking**
Combines mechanical design with embedded software:
- Hardware design considerations
- Firmware optimization
- System-level integration
- End-to-end testing

---

## 📊 GitHub & Open Source

**Current Projects on GitHub:**
- 3 complete, well-documented projects
- Professional security practices (API key management)
- Comprehensive READMEs and guides
- MIT Licensed for collaboration

**Coding Approach:**
- Clean, well-commented code
- Professional documentation
- Security best practices
- Follows embedded systems standards

---

## 🚀 What I'm Seeking

**Ideal Next Opportunity:**
- **Applied AI / GenAI tooling** roles
- **Embedded Systems Development** roles
- **Automotive Software/Electronics** companies
- **Graduate/Trainee programs** in embedded systems
- **R&D teams** combining hardware and firmware

**Preferred Industries:**
- Automotive (natural extension of background)
- Industrial Automation
- Medical Devices
- Aerospace & Defense

---

## 💡 Philosophy

> *"Good engineering requires understanding both the hardware constraints and software capabilities. My background in mechanical engineering gives me unique perspective for designing systems that work reliably in the real world."*

**My Approach:**
- ✅ Understand the physics and hardware realities first
- ✅ Then optimize software and algorithms
- ✅ Validate with rigorous testing
- ✅ Document thoroughly for future engineers

---

## 📍 Location & Availability

**📍 Ingolstadt, Germany**
- Currently pursuing MSc (study + projects)
- Open to internships, graduate programs, part-time opportunities
- Willing to relocate for right opportunity

---

## 🤝 Let's Connect

Interested in embedded systems, automotive technology, or need someone who understands both hardware and software? Let's talk!

### 📧 Contact
- **Email:** [pavankumarginkala@gmail.com](mailto:pavankumarginkala@gmail.com)
- **Phone:** [+49 15510860854](tel:+4915510860854)
- **LinkedIn:** [Pavan Kumar Ginkala](https://www.linkedin.com/in/pavan-kumar-ginkala)
- **GitHub:** [@pavankumar-21](https://github.com/pavankumar-21)

---

## 🏆 Key Achievements

- ✅ **First Class with Distinction** in B.Eng (grade 1.5, German scale)
- ✅ **Fine-tuned Qwen2-VL-7B with QLoRA**: traffic counting error reduced by 65% (team result, group project grade 1.0)
- ✅ **1+ year of R&D and production experience** in the automotive sector
- ✅ **3 complete IoT projects** with cloud integration
- ✅ **Professional standards** in code, documentation, security

---

## 📚 What's Next?

**Short Term (Next 6-12 months):**
- Complete MSc.
- Deepen knowledge of automotive electronics

**Long Term:**
- Specialization in automotive electronics/software
---

<div align="center">

### 🌟 Open to Internships, Graduate Roles & Opportunities 🌟

**[📧 Email](mailto:pavankumarginkala@gmail.com) | [📱 Call](tel:+4915510860854) | [🔗 LinkedIn](https://www.linkedin.com/in/pavan-kumar-ginkala) | [⭐ GitHub Projects](https://github.com/pavankumar-21)**

</div>

---

**Last Updated:** December 2026 | **Status:** M.Eng. Student, open to working-student roles and internships
