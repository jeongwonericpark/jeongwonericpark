<div align="center">

# Jeongwon Park

**Electronics Engineering (AI Track) @ Kyungpook National University**

Agentic AI · RAG Reliability · Multimodal Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jeongwon_Park-0A66C2?style=flat-square)](https://www.linkedin.com/in/jeongwon-park-327276394/)
[![Email](https://img.shields.io/badge/Email-mbb11974@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mbb11974@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-jeongwonericpark-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jeongwonericpark)

</div>

---

## About Me

Undergraduate in **Electronics Engineering (AI Track)** at **Kyungpook National University (KNU)** in Daegu, South Korea. My work focuses on making LLM systems trustworthy where wrong answers matter: measuring how retrieval-augmented generation (RAG) fails when retrieved evidence is polluted, testing abstention-based defenses, and building agentic AI and multimodal applications end to end.

| | |
|:--|:--|
| **Education** | B.S. in Electronics Engineering (AI Track), Kyungpook National University |
| **Global Program** | SJSU Winter Silicon Valley AI & Innovation Program · Selected Participant (Jan 2027) |
| **Research Focus** | Agentic AI · RAG Reliability · Multimodal Systems |
| **Publication** | First author, ACK 2026 — Korea Information Processing Society Fall Conference |
| **Location** | Daegu, South Korea |

---

## Research & Publication

### Response Robustness and Abstention-Based Defense for RAG under Evidence Contamination

`ACK 2026` · Korea Information Processing Society (KIPS) Fall Conference · Undergraduate Track — Smart Maritime Logistics × ICT Mentoring
**First author** · with Soleun An, Hyeonwoo Seo, Donghyun Lee, and Gyuyoung Lee

Quantified how RAG fails in the Korean port-safety regulation domain when retrieved evidence is contaminated, and whether an abstention-inducing prompt mitigates the risk.

- **Pollution volume was not the risk factor.** With the correct clause still in context, injecting up to four confusable clauses from the same document (same item name, near-identical wording, different numbers) kept the error rate under **5%**.
- **Missing evidence was.** Without the correct clause, error rates reached **100.0%** (short-answer) and **86.7%** (explanatory) under the baseline prompt.
- **Abstention trades danger for safety.** An abstention prompt cut errors by more than half (→ **52.9%** / **25.0%**), moving wrong answers to abstentions rather than to correct answers.
- **Selective use matters.** Under normal retrieval, short-answer accuracy was 99.2% → 97.6%, while 11.0% of explanatory responses abstained unnecessarily — so it fits as a safety mechanism enabled when retrieval confidence is low, not always-on.

➡️ [Paper, code & results](https://github.com/jeongwonericpark/2026-smart-maritime-logistics)

---

## Featured Projects

| Project | Summary | Stack |
|:--|:--|:--|
| **[2026-smart-maritime-logistics](https://github.com/jeongwonericpark/2026-smart-maritime-logistics)** | RAG hallucination & abstention-based defense under evidence pollution (ACK 2026, first author) + Streamlit Risk Score verification demo | Python · ChromaDB · GPT-4o-mini · Streamlit |
| **[aws-agentic-ai-bootcamp](https://github.com/jeongwonericpark/aws-agentic-ai-bootcamp)** | Serverless agentic AI: A2A multi-agent manufacturing workflow, menu-ordering AI chatbot, and AWS training certifications | AWS Lambda · Amazon Bedrock · Strands SDK · React |
| **[dream-achiever](https://github.com/jeongwonericpark/dream-achiever)** | Goal & emotion tracking backend with a Gemini-powered chatbot that injects recent records as context | FastAPI · SQLAlchemy · Gemini API |
| **[deep-learning-song-recommender](https://github.com/jeongwonericpark/deep-learning-song-recommender)** | CNN (VGG16) scene classification + HSV brightness mood analysis for image-based music recommendations | TensorFlow/Keras · OpenCV · Python |

---

## Awards & Certifications

### Awards

| Date | Award | Organization |
|:--|:--|:--|
| Dec 2026 | **Excellence Award** — 2026 Data+AI Innovation Challenge, Data Safe Zone Track | Korea Road Traffic Authority (KoROAD) |
| Nov 2026 | **Grand Prize** — AI:CRAFT Hackathon for 27 | KNU AI Innovation Convergence University |

### Certifications

- **AWS Training and Certification** — *Agentic AI Foundations* (Jun 2026), *Developing on AWS* (Jul 2026), *Developing Generative AI Applications on AWS* (Jul 2026)
- **AWS Agent AI Intensive Talent Development Program** — Squarenet Co., Ltd. (powered by AWS), Jun–Jul 2026
- **AI Agent Development (Intensive Intermediate)** — KNU AI Bootcamp, Kyungpook National University, Dec 2026

---

## Tech Stack

**Languages & Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**AI & Cloud**

![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat-square)
![Strands SDK](https://img.shields.io/badge/Strands_SDK-232F3E?style=flat-square)
![Gemini API](https://img.shields.io/badge/Gemini_API-886FBF?style=flat-square&logo=googlegemini&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-4B5563?style=flat-square)

**Data & Tools**

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## Links

- **Email** — [mbb11974@gmail.com](mailto:mbb11974@gmail.com)
- **LinkedIn** — [linkedin.com/in/jeongwon-park-327276394](https://www.linkedin.com/in/jeongwon-park-327276394/)
- **GitHub** — [github.com/jeongwonericpark](https://github.com/jeongwonericpark)

<div align="center">
<sub>Thanks for stopping by — feel free to reach out by email or LinkedIn.</sub>
</div>
