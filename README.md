# Adnan Ali

**Senior Backend Engineer** · Islamabad, Pakistan · Available for remote roles and freelance projects

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/adnanadrana/)
[![Upwork](https://img.shields.io/badge/Upwork-176B38?style=flat-square&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01f0d0f73d9658de0b)

I build Python APIs and background services for retail, healthcare and media teams. My work often starts with a question from someone using the software. Did that payment go through? Where did the video job stall? Can I find the right case before a review?

I started in technical support. That experience still shapes how I debug systems. I start with what the user saw, reproduce the failure and write a test for it.

## Featured projects

### CashGalla · Retail payments and inventory

A cashier retries a payment after a timeout. How do you keep the store from recording the same payment twice?

I built the settlement API to recognize repeat requests with idempotency keys, detect changes to the original payload and lock PostgreSQL rows during concurrent updates. I also scoped data access by store, from API permissions down to database constraints.

I designed and built the Django REST Framework backend and React interface. The MVP runs locally for retail testing, and the source code is private.

### AI video localization · Dubbing and subtitles

I owned two Django backends that coordinated transcription, translation, dubbing and quality review. WebSockets let editors follow each job as it moved between stages. I used a transactional outbox to record outgoing notifications and retry failed webhook deliveries with exponential backoff.

<details>
<summary>Audio timing and testing</summary>

I implemented SMPTE timecode conversion and timing checks to flag drift between audio and subtitles. The platform produced dubbed audio and SRT/VTT tracks. Its test suite included 118 pytest tests.

</details>

### MedFlow · Digital pathology

I integrated case summarization through LangChain and OpenAI models, and voice transcription through Whisper. The platform used Django Channels and Redis for live updates and maintained separate Elasticsearch indices for cases, feedback and tracking events.

### NGLIS · Laboratory information systems

I contributed to a laboratory platform that tracked samples and supported case processing and reporting. The system spanned **5 services, 140+ domain models and 500+ endpoints** across two API versions.

<details>
<summary>How the laboratory services worked together</summary>

Separate services handled clients, access control, cases, triage and aggregation. They exchanged messages through RabbitMQ and could be deployed independently with Docker. The platform used AWS Cognito for authentication and S3 for storage.

</details>

## More engineering work

| Project | What I worked on |
| --- | --- |
| **PTCL · Call quality** | Built Django APIs and audio processing workflows with FFmpeg and pydub for a model that evaluated calls against 22 criteria. |
| **Scam analysis · WhatsApp** | Integrated WhatsApp webhooks, Google Safe Browsing and VirusTotal to assess reported links and track how reports were resolved. |
| **IFL · Industrial document search** | Built 34 API views and integrated Elasticsearch so staff could search scanned machinery manuals. Added LDAP authentication, version history and audit logs. |
| **Clinical auto-reporting** | Developed a 21-endpoint FastAPI service for assembling, reviewing and exporting clinical reports while preserving DOCX formatting. |

<details>
<summary>Diagnostic imaging, loan verification and workforce software</summary>

- **FISH and NG FISH** — Contributed to microscope image capture and analysis workflows. The later pipeline used OpenSlide for whole-slide images, YOLOv8 for object detection and RabbitMQ for asynchronous processing.
- **UBank** — Worked on gold-loan document verification. The application combined OCR, document layout analysis and human review to flag discrepancies across records.
- **HRMIS** — Contributed to a workforce management system covering employee records, payroll, attendance and performance reviews.

</details>

## Tools I use

![Python](https://img.shields.io/badge/Python-24577F?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-0C4B33?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1559A0?style=flat-square&logo=docker&logoColor=white)

| Area | Technologies |
| --- | --- |
| APIs and interfaces | Django REST Framework, OpenAPI, TypeScript, React |
| Data and search | PostgreSQL, Redis, MongoDB, Elasticsearch |
| Messaging and live updates | Celery, RabbitMQ, Kafka, WebSockets, Server-Sent Events |
| AI and media | OpenAI, Gemini, Whisper, LangChain, PyTorch, FFmpeg |
| Deployment and testing | AWS EC2, S3, Docker, Nginx, GitHub Actions, pytest, OpenTelemetry |

## Research and background

**MS in Robotics and Intelligent Machine Engineering** · NUST, 2022  
I studied how image resolution affects blood cell classification in peripheral blood smears, comparing ResNet50, convolutional neural networks and YOLOv5.

<details>
<summary>Academic projects, education and recognition</summary>

- Investigated brain tumor detection with Faster R-CNN, ECG classification with Bayesian analysis and hand gesture recognition with OpenCV.
- Built an industrial motor monitoring system using ZigBee for my BS in Electrical Engineering at The University of Faisalabad, completed in 2018.
- Received the **Steady Contributor Award** at siParadigm Diagnostic Informatics in 2024.

</details>

<details>
<summary>Course certificates and credentials</summary>

- University of Michigan · [Building Web Applications in Django](https://www.coursera.org/account/accomplishments/verify/WFLSG2NLRSRV) and [Web Application Technologies and Django](https://www.coursera.org/account/accomplishments/verify/F7GKRM6GEYUH)
- Stanford Online · [Machine Learning](https://www.coursera.org/account/accomplishments/verify/KAWYN8YA5Z2C)
- IBM / Coursera · [Databases and SQL for Data Science](https://www.credly.com/badges/ecfd711f-a1df-43a8-91ee-2bf15f655886)
- Duke University · [Programming Foundations with JavaScript, HTML and CSS](https://www.coursera.org/account/accomplishments/verify/9MRBZUA5BSMZ)

</details>
