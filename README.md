
# 📡 SmartSpectrum AI

## AI-Based Intelligent Spectrum Sensing and Dynamic Channel Allocation for 5G/6G Cognitive Radio Networks

### KAMESH TECH LAB | Engineering Project Solutions

![Domain](https://img.shields.io/badge/Domain-Wireless_Communication-blue)
![Python](https://img.shields.io/badge/Python-AI-yellow)
![Machine Learning](https://img.shields.io/badge/ML-XGBoost-green)
![XAMPP](https://img.shields.io/badge/Server-XAMPP-orange)
![MariaDB](https://img.shields.io/badge/Database-MariaDB-blue)
![Status](https://img.shields.io/badge/Status-Developed-success)

---

## 1. Project Overview

SmartSpectrum AI is an AI-powered wireless communication 
simulation platform designed to demonstrate intelligent spectrum 
sensing and dynamic channel allocation in cognitive radio networks.

The system integrates digital signal processing, machine learning, 
dynamic resource allocation and an interactive web dashboard to 
identify available wireless channels and manage user connections.

The application runs locally using XAMPP, Python Flask and MariaDB.

---

## 2. Problem Statement

Traditional wireless spectrum allocation methods may result in:

- Inefficient spectrum utilization
- Unnecessary signal interference
- Limited access to available channels
- Ineffective resource allocation
- Difficulty adapting to changing channel conditions

SmartSpectrum AI addresses these challenges in a simulated 
wireless environment using machine learning-based channel sensing.

---

## 3. Proposed Solution

The proposed system analyzes received wireless signals, extracts 
important statistical and frequency-domain features, predicts 
channel occupancy using XGBoost and dynamically allocates available 
channels to secondary users.

## 4. System Architecture

```mermaid
flowchart TD
    A[Wireless Signal Generation] --> B[Noise and SNR Simulation]
    B --> C[Digital Signal Processing]
    C --> D[Energy Detection]
    C --> E[FFT Analysis]
    C --> F[SNR Estimation]
    D --> G[Feature Extraction]
    E --> G
    F --> G
    G --> H[XGBoost AI Model]
    H --> I{Channel Occupancy}
    I -->|Free| J[Dynamic Channel Allocation]
    I -->|Occupied| K[Protect Primary User]
    J --> L[Python Flask Backend]
    K --> L
    L --> M[XAMPP Web Dashboard]
    L --> N[(MariaDB Database)]
    M --> O[Performance Visualization]

    style A fill:#1565c0,color:#fff
    style H fill:#7b1fa2,color:#fff
    style J fill:#2e7d32,color:#fff
    style K fill:#c62828,color:#fff
    style M fill:#0d47a1,color:#fff
    style N fill:#ef6c00,color:#fff
```

---

## 5. Project Development Stages

| Stage | Development Module |
|---|---|
| Stage 1 | Wireless Signal Generation |
| Stage 2 | Digital Signal Feature Extraction |
| Stage 3 | Large-Scale Synthetic Dataset Generation |
| Stage 4 | AI-Based Intelligent Spectrum Sensing |
| Stage 5 | Dynamic Channel Allocation |
| Stage 6 | Comparative Performance Evaluation |
| Stage 7 | Gradio Web Application |
| Stage 8 | Automatic Network Simulation |
| Stage 9 | XAMPP Local Application and Database Integration |

```mermaid
flowchart LR
    A[Signal Generation] --> B[Feature Extraction]
    B --> C[Dataset]
    C --> D[AI Training]
    D --> E[Channel Allocation]
    E --> F[Evaluation]
    F --> G[Web Application]
    G --> H[Local Deployment]
```

---

## 6. Wireless Signal Simulation

The educational simulator considers five wireless channels.

| Channel | Simulated Frequency |
|---|---:|
| CH 1 | 100 Hz |
| CH 2 | 200 Hz |
| CH 3 | 300 Hz |
| CH 4 | 400 Hz |
| CH 5 | 500 Hz |

Signal simulation parameters include:

- Sampling frequency
- Signal frequency
- Gaussian noise
- Signal-to-noise ratio
- Primary user occupancy
- Connection duration
- User arrival probability

These frequencies are selected for educational signal processing 
and do not represent actual cellular operating frequencies.

---

## 7. Intelligent Feature Extraction

The AI model receives 16 numerical signal features.

| No. | Feature |
|---:|---|
| 1 | Frequency |
| 2 | Signal Energy |
| 3 | Mean |
| 4 | Standard Deviation |
| 5 | RMS |
| 6 | Peak Amplitude |
| 7 | Dominant Frequency |
| 8 | FFT Peak |
| 9 | Estimated SNR |
| 10 | Spectral Entropy |
| 11 | Spectral Centroid |
| 12 | Skewness |
| 13 | Kurtosis |
| 14 | Crest Factor |
| 15 | Zero Crossing Rate |
| 16 | Band Energy Ratio |

---

## 8. AI-Based Spectrum Sensing

```mermaid
flowchart TD
    A[Received Signal] --> B[Extract 16 Signal Features]
    B --> C[Trained XGBoost Model]
    C --> D[Occupancy Probability]
    D --> E{Score at or above threshold?}
    E -->|Yes| F[Occupied Channel]
    E -->|No| G[Available Candidate]

    style C fill:#7b1fa2,color:#fff
    style F fill:#c62828,color:#fff
    style G fill:#2e7d32,color:#fff
```

The trained model estimates the probability of channel occupancy.

The decision threshold determines whether a channel is considered 
occupied or a candidate for allocation.

---

## 9. Dynamic Channel Allocation

```mermaid
flowchart TD
    A[New User Request] --> B[Check AI Channel Status]
    B --> C{Available unassigned channel?}
    C -->|Yes| D[Select Lowest Busy Score]
    D --> E[Allocate Channel]
    E --> F[User Connected]
    C -->|No| G[Waiting Queue]
    G --> H[Monitor Channel Availability]
    H --> C
    F --> I[Completion or Channel Release]
    I --> H

    style E fill:#1565c0,color:#fff
    style F fill:#2e7d32,color:#fff
    style G fill:#ef6c00,color:#fff
```

The allocation mechanism manages:

- Available channels
- Occupied channels
- Connected secondary users
- Waiting users
- Connection release
- Automatic reallocation
- Primary user protection

---

## 10. Example Demonstration

Consider the following initial simulated network condition.

| Frequency | AI Channel Status | User Allocation |
|---:|---|---|
| 100 Hz | Occupied | Not allocated |
| 200 Hz | Available | User 1 |
| 300 Hz | Occupied | Not allocated |
| 400 Hz | Available | User 2 |
| 500 Hz | Occupied | Not allocated |

When User 3 requests a connection, no additional unassigned free 
channel is available.

User 3 enters the waiting queue.

When User 1 releases the 200 Hz channel, the allocation engine 
can automatically assign the channel to User 3 if it remains free.

```mermaid
flowchart LR
    A[User 1 releases 200 Hz] --> B[Channel available]
    C[User 3 waiting] --> D[Allocation Engine]
    B --> D
    D --> E[User 3 connected]

    style E fill:#2e7d32,color:#fff
```

---

## 11. SmartSpectrum AI Dashboard

The interactive dashboard provides:

### Network Controls

- AI decision threshold
- SNR adjustment
- Noise deviation
- Connection duration
- Channel selection
- Manual and automatic simulation

### Network Monitoring

- Total channels
- Available channels
- AI-detected occupied channels
- Connected users
- Waiting users

### Performance Monitoring

- Allocation rate
- Blocking rate
- Channel utilization
- Interference rate
- Completed connections

### Analysis Modules

- Channel details
- Signal and FFT visualization
- Users and events
- Performance history
- Comparative performance
- Saved simulation records

---

## 12. Comparative Performance Evaluation

Reported Stage 6 simulation results at traffic load 100:

| Performance Metric | Random Allocation | Energy Detection | Proposed AI |
|---|---:|---:|---:|
| Allocation Rate (%) | 100.00 | 85.10 | 100.00 |
| Interference Rate (%) | 36.63 | 16.52 | 2.45 |
| Free Spectrum Utilization (%) | 43.43 | 8.20 | 47.85 |
| Completion Rate (%) | 100.00 | 0.10 | 56.10 |

### Interference Rate Comparison

```mermaid
xychart-beta
    title "Interference Rate (%) - Lower is Better"
    x-axis ["Random", "Energy Detection", "Proposed AI"]
    y-axis "Interference (%)" 0 --> 40
    bar [36.63, 16.52, 2.45]
```

### Free Spectrum Utilization

```mermaid
xychart-beta
    title "Free Spectrum Utilization (%)"
    x-axis ["Random", "Energy Detection", "Proposed AI"]
    y-axis "Utilization (%)" 0 --> 60
    bar [43.43, 8.20, 47.85]
```

The proposed AI approach achieved the lowest interference rate 
in the reported simulation comparison.

The relative reduction in interference compared with random 
allocation is approximately 93.31%.

However, its reported completion rate is lower than random 
allocation. Completion accounting requires further verification.

These results are simulation-specific and do not represent 
performance measurements from a physical 5G/6G network.

---

## 13. Software Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[HTML CSS JavaScript Dashboard]
    B --> C[Apache PHP API Proxy]
    C --> D[Python Flask API]
    D --> E[Wireless Simulation Engine]
    D --> F[XGBoost Model]
    D --> G[(MariaDB Database)]
    G --> H[Saved Simulation Records]

    style B fill:#1565c0,color:#fff
    style D fill:#7b1fa2,color:#fff
    style F fill:#2e7d32,color:#fff
    style G fill:#ef6c00,color:#fff
```

## 14. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | XGBoost, Scikit-learn |
| Signal Processing | NumPy, SciPy |
| Data Analysis | Pandas |
| Development Environment | Google Colab |
| Frontend | HTML, CSS, JavaScript |
| Backend | Flask |
| Local Web Server | XAMPP, Apache, PHP |
| Database | MariaDB |
| Version Control | GitHub |

---

## 15. Database Management

The database stores:

- Simulation runs
- User allocation records
- Network events
- Performance history
- User action logs

This enables the analysis and review of previous simulation runs.

---

## 16. Key Advantages

- AI-powered channel occupancy estimation
- Dynamic wireless resource allocation
- Interactive visual demonstration
- Automatic user management
- Performance comparison with conventional methods
- Local execution after installation
- No dedicated RF hardware required for the simulation

---

## 17. Potential Applications

- Cognitive Radio Network Research
- Wireless Communication Education
- AI-Based Spectrum Management
- Dynamic Frequency Allocation Research
- Intelligent Network Optimization
- Engineering Laboratory Demonstrations

---

## 18. Suitable Engineering Domains

- Electronics and Communication Engineering
- Computer Science and Engineering
- Information Technology
- Artificial Intelligence and Machine Learning
- Electrical and Electronics Engineering
- Telecommunication Engineering

---

## 19. Project Learning Outcomes

Students can learn:

- Fundamentals of wireless communication
- Digital signal processing
- Frequency-domain analysis
- Machine learning classification
- Dynamic resource allocation
- Web application development
- Python and PHP integration
- Database management
- Experimental performance evaluation

---

## 20. Future Enhancements

- Real-world validation using Software Defined Radio
- Realistic channel fading and traffic models
- Deep learning-based spectrum sensing
- Reinforcement learning-based allocation
- Multi-cell network simulation
- Edge AI integration
- Extended evaluation under different network conditions

---

## 21. Technical Support

KAMESH TECH LAB provides engineering project learning 
and technical guidance, including:

- Software installation guidance
- Source code explanation
- AI model workflow explanation
- System architecture explanation
- Demonstration training
- Project documentation guidance
- Viva preparation

---

## 22. Source Code Availability

This public repository is intended exclusively for 
project demonstration and portfolio presentation.

The complete implementation, trained model and supporting 
development files are maintained in a private repository.

---

## Disclaimer

SmartSpectrum AI is a software-based educational simulator.

It does not transmit wireless signals or operate an actual 
5G/6G network. Physical radio deployment requires additional 
hardware, validation and appropriate authorization.

---

## Developed By

### KAMESH TECH LAB

**Artificial Intelligence | Machine Learning | Wireless Communication | Engineering Project Development**

© 2026 Kamesh Tech Lab. All rights reserved.
