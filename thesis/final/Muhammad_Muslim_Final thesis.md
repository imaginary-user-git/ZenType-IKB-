VILNIUS UNIVERSITY

KAUNAS FACULTY

INSTITUTE OF SOCIAL SCIENCES AND APPLIED INFORMATICS

Study programme Information Systems and Cyber Security

State code 6121BX003

**MUHAMMAD MUSLIM**

BACHELOR ‘S THESIS

**DEPLOYING AND ANALYZING A HONEYPOT FOR CYBERSECURITY RESEARCH**

Kaunas 2025

VILNIUS UNIVERSITY

KAUNAS FACULTY

INSTITUTE OF SOCIAL SCIENCES AND APPLIED INFORMATICS

**MUHAMMAD MUSLIM**

BACHELOR THESIS

**DEPLOYING AND ANALYZING A HONEYPOT FOR CYBERSECURITY RESEARCH**

Allowed to defend \_\_\_\_\_\_\_\_\_\_\_\_\_\_ Bachelor student \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

(signature)

Scientific Advisor \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

(signature)

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

(Scientific degree of the advisor, scientific

pedagogical name, name and surname)

Thesis submitted on \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Registration No: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

(signature)

Kaunas 2025

**§CONTENTS**

[INTRODUCTION 6](#_Toc216318017)

[1\. ANALYSIS 9](#_Toc216318018)

[1.1 General object characteristics 9](#_Toc216318019)

[1.1.1 Analysis of cybersecurity education challenges 9](#_Toc216318020)

[1.1.2 What is a honeypot. 10](#_Toc216318021)

[1.1.3 Types of Honeypots 10](#_Toc216318022)

[1.2 Analysis of functions, Information flows and existing honeypot solutions. 12](#_Toc216318023)

[1.2.1 Market analysis 14](#_Toc216318024)

[1.2.2 Comparison to other honeypots 15](#_Toc216318025)

[1.2.3 Assessment of Development Alternatives 17](#_Toc216318026)

[1.2.4 Data Collection Policy: 18](#_Toc216318027)

[1.3 Company’s information management policy 19](#_Toc216318028)

[1.4 Summary of the Analytical Part and Direction of the Study 19](#_Toc216318029)

[1.4.1 Justification of development tools 19](#_Toc216318030)

[1.4.2 Use Case diagram of the proposed solution 20](#_Toc216318031)

[2\. TECHNICAL TASK 22](#_Toc216318032)

[3\. PROJECT PART 24](#_Toc216318033)

[3.1 Purpose 24](#_Toc216318034)

[3.2 Logical structure 24](#_Toc216318035)

[3.3 Functional Requirements 25](#_Toc216318036)

[3.4 Non-Functional Requirements 26](#_Toc216318037)

[3.5 Hierarchy Of Computerized Functions 28](#_Toc216318038)

[3.6 1.2 Computerized System Work Flow 29](#_Toc216318039)

[3.7 Data flow of the computerized function 30](#_Toc216318040)

[3.8 Conceptual Object Model 32](#_Toc216318041)

[3.9 1.4 System States And Processes 33](#_Toc216318042)

[3.10 Formal description of calculations 34](#_Toc216318043)

[4\. SOFTWARE IMPLEMENTATION 37](#_Toc216318044)

[4.1 Classification and coding system 37](#_Toc216318045)

[4.2 Input Data Specification 38](#_Toc216318046)

[4.3 Output Data Specifications 39](#_Toc216318047)

[4.4 Database Project 40](#_Toc216318048)

[4.5 Information processing 43](#_Toc216318049)

[5\. CONCLUSION 44](#_Toc216318050)

[6\. Bibliography 45](#_Toc216318051)

**TABLE OF FIGURES:**

[Figure 1:Activtiy diagram of the current process 12](#_Toc215842704)

[Figure 2: Activity diagram of the proposed system 12](#_Toc215842705)

[Figure 3: Leading companies and the market trend for deception tech 13](#_Toc215842706)

[Figure 4: Tpot dashboard (Anon, tpotce, 2020) 15](#_Toc215842707)

[Figure 5: Use case diagram of the prosed solution 19](#_Toc215842708)

[Figure 6: Hierarchy of computerized functions 28](#_Toc215842709)

**TABLE OF TABLE:**

[Table 1:Comparative analysis of different types of honeypots 14](#_Toc215842793)

[Table 2: Logical structure 23](#_Toc215842794)

[Table 3: Functional requirements 24](#_Toc215842795)

[Table 4: Non Functional requirments 25](#_Toc215842796)

# INTRODUCTION

With Cyber-attacks on the rise and SSH (secure shell) being one of the main targeted services due to its wide use in a variety of services in remote server’s administration it’s being used by attackers to exploit weak credentials, misconfigurations, and zero-day vulnerabilities to achieve unauthorized access. To mitigate and study these attacks, honeypots are frequently used to lure attackers and study their patterns like what they are trying to hack, what methodologies are being used, what attacks are being used, and what the intent of the hacker is without them having access to the actual system. It has become a key tool in today’s cybersecurity community to monitor such cases, build defenses, and prevent these attacks on the actual servers if a hacker tries to.

However, existing honeypot solutions such as Cowrie, Dionaea, and Kippo are complex to install and operate, making them unsuitable for beginners. Therefore, the research problem addressed in this thesis is how to design a beginner-friendly honeypot that provides realistic insights into SSH and HTTP attacks while remaining secure and easy to deploy.

Although tools like Cowrie, Dionaea, and Kippo exist to provide insights, they are quite advanced and the setup for them requires some knowledge and know how of systems and IT and can prove to have overwhelming information for beginners.

The object of the thesis is to design and operate a simulated monitoring environment that logs, stores, and analyzes attacker interactions with the simulated SSH and HTTP services. This includes the processes of logging the interactions made with the honeypot, generating realistic system responses for the interactions, and analyzing attacker interaction within an isolated honeypot environment.

**Aim of the thesis:**

To implement a beginner friendly, easy to setup honeypot that logs SSH and HTTP traffic.

**Objective of the thesis:**

1.  To analyze the market trends for deception technology and explore existing solutions.
2.  Based on the analysis, make functional requirements and design the system architecture.
3.  To develop the honeypot, implementing the SSH and HTTP services with the logging pipeline.
4.  To experiment with the honeypot using simulated attack.
5.  To evaluate the detection capabilities of the honeypot and its educational effectiveness.

The preparation of this thesis was done using analysis and summary of scientific literature and documentation. Moreover existing solutions were tested for their functionality and features to conclude an understanding of the workings of a honeypot.

Honeypot will utilize Python 3.10 with the Paramiko library to emulate an SSH connection/terminal and flask for the API layer. Data flow and storage will be handled by the elastic stack while the front-end is developed using React 18 and Leaflet.js. Google Gemini API will be used for the AI features. UML language used for design and development of workflow features and draw.io will be used as the CASE tool.

The thesis resulted in successful implementation of an educational honeypot that logs real time attacks running on a docker in a complete isolated environment. An AI generated SSH filesystem that can be set as per the users specification with an AI summarizer to explain the logs which offers a unique and engaging experience for the user.

The primary concerns with the honeypot was balancing realism with security. Since the system makes use of an emulated shell which just pretends to run the commands. To do this majority of the commands had to be mapped to write out exactly what it should look like on specific inputs, which was the hardest part because any command I didn’t manually script would break the illusion.

The thesis is split into 4 parts. Analysis, Technical Task, Project part and software implementation. The analysis chapter covers identifying the research problem, comparative analysis of the existing honeypots. The result of the analytical part will be the proposal of the solution.

The technical chapter details the functional requirements, outline the necessary development tools and assessment criteria moreover, for the project part the thesis details the architectural and logical structure of the honeypot mainly focusing on design, data flow, input and output data specification and user interface design.

The software implementation part describes the physical construction, contains screenshots of the user interface and also defines the results of test validation from simulated attacks and includes the user guide.

Wide range of literary source were used to form the analytical part and to formulate the structure of this thesis. Mainly using research papers like (Żatuchin, 2025) published in journals and academic articles. The thesis was written using methodological guidelines provided by the university

The honeypot was developed with the intent of running it locally in virtualized environment (Docker) and has been tested with various attack scripts to test usability and functionality in real scenarios.

The structure and the scope of the thesis. The number of chapters of the thesis is indicated and the number of pages, tables, figures and appendices is provided.

# ANALYSIS

This chapter will cover the gap between theoretical cybersecurity education and practical skill you, focusing on the urgency of the for accessible isolated experimentation environment. By analyzing the technical limitations and resource demands of existing solutions. This will further cover market trends and development alternatives to justify the integration of AI for simplifying the process of analyzing logs.

## General object characteristics

The aim for the analytical part is to understand the factors that create a need for an educational cybersecurity platform, realize the shortcomings of existing honeypot solutions and justify the creation of “Pooh’s Honeypot Gateway”. This research will focus on finding out the gap between complexity of modern day solution and explore gaps that could be bridged through the implementation of AI.

### Analysis of cybersecurity education challenges

The research object focuses on the domain of Cybersecurity education and thereat intelligence gathering. In todays landscape the need for the cybersecurity professionals is outnumbering the supply. However the problem with the entry in the profession is the high barrier to entry.

The courses and degrees gained through traditional education path do not provide enough practical knowledge for students to be able to work in corporate environments using enterprise level tools. Due to this there is a significant gap between experienced professionals who are well versed in cybersecurity and the fresh graduates entering the workforce.

A study observed that beginners/new learners find it difficult or face challenges to setup their learning environment and these obstacles deter students from continuing. (Hwee- Kam & Pairin , 2019)

To understand attacks students, need to have firsthand experience however deploying vulnerable servers on a network to lure attackers is dangerous without isolation which students and beginners often lack the skill to configure. Moreover using complex tool can be intimidating for students. If the concepts are thought from the root it can help students develop strong fundamentals, enabling them to use advanced tools more confidently and effectively. (Connor Nelson & Yan Shoshitaishvili, 2024)

The objective of this research is to simplify the process of demonstrating cyber attacks in real time within an isolated and controlled environment. To make it easier for users to understand fundamental concepts.

### Concept of honeypots.

A honeypot is a cybersecurity tool that uses a manufactured attack target to lure cybercriminals away from legitimate targets. They also gather intelligence about the identity, methods and motivations of the attackers.

A honeypot can be modeled after any digital asset, including software applications, servers or the network itself. It is intentionally and purposefully designed to look like a legitimate target, resembling the model in terms of structure, components and content. This is meant to convince the adversary that they have accessed the actual system and encourage them to spend time within this controlled environment.

The honeypot serves as a decoy, distracting cybercriminals from actual targets. It can also serve as a reconnaissance tool, using their intrusion attempts to assess the adversary's techniques, capabilities and sophistication.

The intelligence gathered from honeypots is useful in helping organizations evolve and enhance their cybersecurity strategy in response to real-world threats and identify potential blind spots in the existing architecture, information and network security. (Vaideeswaran, 2025)

### Types of Honeypots

**Email trap or spam trap:** An email embedded on websites and only bots can find and use it when someone send and email it is known that the email is a spammer and can be blocked.

**Decoy Database:** Vulnerable database set up so that attackers can try and attack it and the admins are able to monitor the people trying to attack them moreover it helps them keep updated on the latest attacks and methodologies that hackers use.

**Malware Honeypot:** This is a fake app or API and it’s used to trick viruses and malware into attacking it. Once the malware has been infiltrated, the users are able to monitor and build their defenses better.

**Spider Honeypot:** Similar to the spam honeypot, a spider honeypot is designed to trap web crawlers, sometimes called spiders, by creating web pages and links only accessible to automated crawlers. Identifying these spiders can help organizations understand how to block malicious bots, as well as ad-network crawlers. (Vaideeswaran, 2025)

This thesis focuses on developing a medium interaction honeypot, which will simulate SSH and HTTP services using Python libraries. This level of integration is used to balance the level of realism and safety while being able to monitor attacker behavior.

The logs are collected from the sources are displayed on an SIEM (security information and event management). The SIEM model used in this honeypot is based on the ELK stack:

Filebeat, Elasticsearch and Kibana.

The cyber kill chain framework explained that the attackers go through a stage called reconnaissance such as port scanning and delivery such as SSH brute force. (Martin, 2025). The honeypot is specifically engineered to capture indicators from these early stages, enabling the system to observe attack patterns before deeper compromise occurs.

The system architecture will rely on docker to ensure isolated experimentation; each service will be deployed as a separate container. This will ensure:

-   isolation between vulnerable components and the host system,
-   simplified deployment and reproduction of the environment,
-   modularity, allowing each component to be updated or replaced independently.

Modern day cybersecurity is increasingly incorporating the use of AI to analyse complex or ambiguous log data (Kuriakos, 2025). Large Language Model (LLM) can recognize intent in text based logs through patterns. Which allow them to detect patters that rule based system might miss. In the project a hybrid detection system is used:

-   Metadata is extracted from each log entry.
-   An LLM analyses unclear or unusual logs and suggests a likely attack type.
-   If the AI cannot classify the event, rule-based signatures act as a fallback.
-   The log is enriched with an attack category, severity level, and explanation.

### Market analysis

HoneyPot comes under the category of a deception tool. It is used to lure attackers in. As per (datainsightsmarket, 2024) The market for these tools have been increasing because of the rising cyber threats Deception tach adds and extra layer of protection over the pre existing tools (Global Deception Technology Market, 2025) The global deception technology market is projected to grow from USD 2.6 billion in 2025 to USD 5.18 billion by 2030, at a CAGR of 14.75% during the forecast period as reported by (mordorintelligence.com, 2025). Moreover, the key sectors adapting to this are Finance , Healthcare, Government and SMEs (Global Deception Technology Market, 2025) Another article reports

“ _The global deception technology market size was USD 1.95 billion in 2023. The market is projected to reach USD 2.22 billion in 2024 to USD 5.94 billion in 2032 at a CAGR of 13.1% during the forecast period (2024-2032). North America dominated the global deception technology market with a share of_ _40.51% in 2023.”_ (deception-technology-market-102220, 2025)

Source: (Deception Technology Service Growth Opportunities and Market Forecast 2025-2033: A Strategic Analysis, 2024)

Figure 3: Leading companies and the market trend for deception tech

## Analysis of functions, Information flows and existing honeypot solutions.

The functional requirements for an educational honeypot system is built upon a planned information that transforms raw data from the SSH and HTTP logs into easy to understand insights additionally using AI to create file systems, being able to summarize logs and recognize patterns. However the current systems are built and suited for enterprise and professional.

Currently the problem isn’t that better tools don’t exist, it’s that the better tools are too resource intensive for widespread for educational use in developing contexts which leaves a student with using CLI tools that take their own time of figuring out, here described below is how the information flows generally in current systems:

-   Collection of data threat data is mainly done using CLI tools, such as standard Cowrie (SSH/Telnet interaction) or TCPDump deployed on Virtual Private Servers (VPS) (Spitzner, Addison Wesley, & Buster, 2002). These tools purpose it to act as passive recording devices. While effective for raw data capture, they lack integrated pipelines for immediate extraction let’s say a dashboard per say, requiring students to access logs through independent shell sessions.
-   Standard educational setups rarely implement automatic logs enrichment. Raw logs are usually stored in plain text files for example JSON or auth.log. Students are on able to distinguish if this attack is from a malicious actor or a bot. They are required to use external tools most of the times. (Figure 1) For example Whois lookups or GeoIP websites to contextualize the attack, discontinuing the flow of investigation and increasing extraneous cognitive load (Sweller, 1988 )
-   Information is mostly presented through static text editors (cat, tail, vim) or, in enterprise grade honeypots like T-Pot, through complex SIEM dashboards designed for senior security engineers. These interfaces present dense, complex data without teaching or guide, making it difficult for beginners to make a mental models of the attack vectors (Dilshoda & Gulonora , 2007)

### Comparison to other honeypots

Honeypots can be deceptive and might look very simple but they are complex to setup being protected while exposing a small part is important for these tools. As stated in this article (Suastegui, 2024) one of the cons of honeypots is its complex and very resource intensive,

“_Resource Intensive: Setting up and maintaining honeypots requires significant resources, including time, technical expertise, and ongoing management, to remain effective and secure_.”

Here are some honeypots that are one of the leading in the market:

1.  **Cowrie:** A medium- to high-interaction SSH and Telnet honeypot that emulates a full shell environment and supports file downloads. Requires more resources and setup time suitable for advanced research and production environments. (Anon, Cowrie, 2020)
2.  T-Pot: An all-in-one multi-honeypot platform integrating various honeypot daemons with ELK stack for visualization. It requires significant resources and setup time. (Anon, tpotce, 2020)

Here are some shortcomings of the current systems:

-   Cowrie works with a static filesystem image (often a fs.pickle file). This means the filesystem is more or less the same for every attacker. Experienced attackers can easily "fingerprint" Cowrie by checking for specific default files or by just not being able to delete files. For students, this is academically limiting, the terminal does not react realistically to their commands, breaking the immersion required for effective learning.
-   Modifying the Cowrie filesystem to recreate a specific scenario, for example: simulate a hospital server. It requires complex manual editing of the pickle file or directory structures, which is a high barrier for educators creating custom labs and for students themselves.
-   T-Pot is extremely resource intensive to run, typically requiring a minimum of **8GB to 16GB of RAM** and significant disk space to run its many docker containers. This makes it difficult to run for students who are usually limited to average laptops.
-   T-Pot generates massive amounts of data through out many protocols constantly at the same time. For a beginner, distinguishing between a relevant SSH attack and background internet noise on a crowded Kibana dashboard (Figure 2) is overwhelming. It lacks a simplified "educational view" that students require.

Figure 4: Tpot dashboard (Anon, tpotce, 2020)

In the current process of existing honeypots the developers require the user to practice “discovery learning” where users explore logs and deduce the patters and the functionality on their own using some documentation. (Nagvekar, Syaamantak Das, & Sridhar Iyer, 2025)

Table 1

**Comparative analysis of existing honeypots**

**Criteria**

**Cowrie (Standard)**

**T-Pot (Platform)**

Primary use case

Research & data collection

Professional threat intelligence

Filesystem interaction

Static: uses a fixed fs.pickle file. Identical file structure for every attacker.

Static/complex: depends on the underlying docker containers used.

Log presentation

Raw text: json or plain text logs via cli. No native gui.

Complex dashboard: kibana dashboards with high data density (elk stack).

Data enrichment

Manual: user must use external tools for geoip or dns lookup.

Automated: built-in, but results are mixed with massive noise.

System requirements

Low (runs on raspberry pi/vps).

High: requires 8gb-16gb ram and substantial disk space.

Source: Created from google Gemini (Google, 2025) using the comparison above

### Assessment of Development Alternatives

To develop a system that meets the needs of education accessibility and advanced analysis the following tools were compares

Programming language:

-   GoLang: Known for good performance and flexibility. However the learning curve to develop and implement this system in Goloang would be challenging.
-   Python: Offers a reliable and inclusive ecosystem of cybersecurity libraries eg. Paramiko and Scapy.

While GoLang is faster, Python would be better for this development of specific educational use case due to its readability and the availability of libraries that simplify network protocol emulation. (Żatuchin, 2025)

Log storage:

-   Relational databases (MySQL/PostgreSQL): These always require strict schemas. Attack data is more often than not unstructured and unpredictable, making SQL too rigid and inefficient for this purpose.
-   NoSQL document stores (Elasticsearch): Made for unstructured JSON data and high speed full text search.

Elasticsearch is the industry standard for SIEM applications due to its high performance in data retrieval due to it being scheme free (Fdhila, 2023).

Log analysis:

-   Local LLMs e.g., Llama 3: These do offer completel privacy but due to the nature of hosting or running an LLM it is very resource incentive thus making it a poor choice for developing this system.
-   Cloud LLMs API (Google Gemini or OpenAI): These are all pre hosted LLM’s that can be used using API requests making them very easy to implement and use.

Google Gemini (Flash models) provides a balance of massive context windows and low latency, required for analyzing large log files in real time without crashing a users computer. (Xin, 2024)

## Company’s information management policy

Although Pooh’s honeypot is used in student setting and does not process any legitimate user data but it does follow simplified guidelines for handling.

## Summary of the Analytical Part and Direction of the Study

Based on the analysis of existing shortcomings, this section covers the requirements for the honeypot, justifies the selection of specific development tools and summarize the analytical chapter.

### Justification of development tools

-   Honeypot Logic: Python 3.11 (Paramiko & Flask): Python is selected for its extensive ecosystem of network protocol libraries. Paramiko allows for the granular emulation of the SSH protocol (RFC 4253), enabling the capture of credentials and keystrokes without granting real shell access. Flask is utilized to emulate vulnerable HTTP endpoints.
-   Data Storage: Elasticsearch 8.11: A NoSQL document store is chosen over relational databases (like MySQL) due to the unstructured nature of security logs. Elasticsearch provides the capability to ingest thousands of events per second and offers the full-text search capabilities required for the "SIEM Interface" aspect of the curriculum.
-   Frontend Framework: React 18: To facilitate the real-time "Attack Map" and live log streaming, a component-based reactive framework is necessary. React’s virtual DOM ensures that high-frequency updates (e.g., 10+ attacks per second) do not degrade browser performance.
-   Log Enrichment: Filebeat 8.11: To automate the "Processing" phase identified in 1.2.1, Filebeat is selected. It acts as a lightweight shipper that intercepts logs and enriches them with GeoIP data before they reach the database, automating the geographical correlation process for students.
-   AI Engine: Google Gemini 2.0-flash: Chosen for its low latency and high context window. This model balances the cost-effectiveness required for an educational tool with the reasoning capabilities needed to de-obfuscate complex attack strings.

APPROVED

Supervisor: Prof., Dr. Ilona Veitaitė

Bachelor student: Muhammad Muslim

Date: 1/09/2025

# TECHNICAL TASK

1.  **TITLE OF THE WORK (TOPIC):**

Deploying and analyzing a honeypot for cybersecurity research.

1.  **CONTENT OF ANALYTICAL AND RESEARCH WORK:**
    1.  What is a honeypot
    2.  Types of Honeypots
    3.  Market analysis
    4.  Comparison to other honeypots
    5.  investigation of functional requirements and information flow modeling

1.  **FUNCTIONS OF THE DESIGNED SYSTEM:**
    1.  Emulation of SSH and HTTP services to capture logs for unauthorized access attempts, credentials, and command execution.
    2.  Generation of dynamic, context-aware filesystems using AI to simulate realistic server environments.
    3.  Real time log aggregation and automated summarization of attack intent using AI agents.
    4.  Output of attack telemetry via an interactive dashboard (React) and structured log storage (Elasticsearch).
2.  **SYSTEM DESCRIPTION DOCUMENTS AND INSTRUCTIONS:**
    1.  Application installation file
    2.  Guidelines for using the tool.
    3.  System structure overview
3.  **SYSTEM DESIGN TOOLS, SOFTWARE AND HARDWARE REQUIREMENTS:**
    1.  **Design and logic modeling tools:** Draw.io, Lucidchart, Mermaid.js, ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), GitHub Copilot, flowcharts, and domain modeling.
    2.  **Backend and core logic tools:** Python (main language), Docker (for containerization), Bash (for scripting), AI assistance tools (ChatGPT, GitHub Copilot) – no PHP or XAMPP needed for core honeypot.
    3.  **Development tools:** Python (Paramiko, Flask), React.js, Google Gemini API
    4.  **DB and Log control system:** Elasticsearch (NoSQL) and Filebea
    5.  **Development environment:** Visual Studio Code (VS Code) with Python extension and Docker extension for script development and container management.
    6.  **System operating environment:** Ubuntu Linux (preferred for deployment), Windows 10 or higher (suitable for development and testing with Docker or WSL2).
    7.  **Browser for documentation and visualization:** Microsoft Edge or Google Chrome useful for viewing documentation, diagrams, and optional dashboards.
    8.  **Optional tools:** Postman (for testing API endpoints if extended), Jupyter Notebooks (for analysis script presentation), Appsmith (optional GUI for log viewing), Git (for version control), Wireshark (for network traffic inspection).
    9.  **Technical equipment requirements:** Intel Core i5 (8th Gen+), 3.10 GHz, 8GB DDR4-SDRAM (Required for Elastic Stack), 20GB SSD.
4.  **INFORMATION SYSTEM TESTING AND EVALUATION**:
    1.  Unit and integration testing of each module (capture, analyze, generate).
    2.  Evaluation through simulated attack scenarios to validate system responses.
    3.  Performance and stress testing of log processing and alert generation components.
    4.  Comprehensive evaluation of test results documented.
    5.  Evaluation of the system's detection capabilities and AI response accuracy.

1.  **WORK DELIVERY REQUIREMENTS:**
    1.  Comprehensive thesis following the provided methodological guidelines;
    2.  Oral presentation and defense (6-8 minutes) supported by a PowerPoint presentation (pptx format).

# PROJECT PART

This chapter explains the functional requirements identified in the Analytical Part into a concrete software design. It sets the hierarchical structure of functions, the flow of data through the system, the data models used for storage, and the algorithmic logic being used in the AI-driven components.

## Purpose

The system is designed as a distributed application using a microservices architecture pThe project aims to create a simplified SSH honeypot that is easy for beginners to deploy, and require minimal resources, understand, and extend. Its primary purpose is to offer a valuable learning experience and an accessible entry point into the world of honeypots, bridging the gap left by more advanced and complex existing tools like Cowrie, Dionaea, and Kippo which require significant technical knowledge to set up.

By simulating a basic SSH server, this project allows users to learn about intrusion detection and log analysis in a controlled environment, providing practical experience crucial in the modern cybersecurity landscape without overwhelming them with advanced information but it excludes real operating system emulation or any offensive "hack back" capabilities. The honeypot acts as a decoy server to attract attackers, enabling the study of their methodologies, attack patterns, and intent without compromising actual systems. This intelligence helps in building defenses and preventing real attacks on servers.

This diagram illustrates the broken down workflow of existing honeypot solutions, where students usually have to parse raw logs via CLT. The process forces users to rely on external tools for context, leading to high cognitive load and constant context switching that hinders effective learning.

This figure depicts the automated information flow of the proposed system, where log capture, GeoIP enrichment, and AI-driven analysis occur simultaneously within an internal pipeline. By processing data before presentation, the system delivers immediate, synthesized insights to the student through a unified dashboard, eliminating the need for manual correlation

Source: Made by the author by Muhammad Muslim (2025)

Figure 1:Activtiy diagram of the current process

Source: Made by the author by Muhammad Muslim (2025)

Figure 2: Activity diagram of the proposed system

This Use Case shows a high level view of the honeypots functionality an attacker will be able to attack the honeypot and the honeypot will emulate an ssh shell and the honeypot will log it. The user will be able to view the logs and have control panel of the honeypot, generate filesystem for the ssh and be able to edit it manually. The user will also be able to take advantage of the AI to summarize the logs and chat with it.

Source: Created by the author by Muhammad Muslim (2025)

Figure 5: Use case diagram of the prosed solution

## Functional Requirements

I used “chatgpt” (OpenAI, 2025) for some non functional requirements and I had to adjust them according to my scope as it gave requirements like support for multiple protocol and integration with threat intelligence platforms.

Eg of a prompt that I used: “give me functional and nonfunctional requirements according to my honey pots scope”

Table 3: Functional requirements

Source: Made by the author by Muhammad Muslim using the help of copilot

ID

Requirement Name

Description

FR1

Listen on port 22

The honeypot must listen on tcp port 22 for incoming ssh connections.

FR2

Display ssh banner

On connection, display a realistic ssh version banner (e.g., openssh format).

FR3

Prompt for credentials

Prompt the user for a username and password.

FR4

Log login attempts

Log each login attempt with ip, port, username, password, and timestamp and payload.

FR5

Simulate shell access

After login, present a fake shell prompt (e.g., "$ ") to the attacker.

FR6

Capture command inputs

Log all commands typed at the fake prompt with timestamp and ip.

FR7

Store logs locally

Save all logs to a json file named honeypot\_log.json on the local machine temporarily and then transfers to elastic search.

FR8

AI driven Log Analysis

The honeypot must use an LLM to analyze raw logs and return summaries

FR9

Manual start/stop control

The honeypot can be started/stopped by the user manually from the terminal.

FR10

Run in isolated environment

The honeypot must be deployable in a vm or docker container.

FR11

Run Script for simulation

The honeypot should have a feature to run scripts so that the user is able to understand how attacks look like

FR12

Dual interface Visualization

Honeypot should have a react frontend and also a Kibana interface for exploration

FR13

Hot reload config

The system should apply configuration changes under 5 seconds.

FR14

Vulnerable web application

Honeypot should simulate a web server able to capture traffic.

FR15

Session isolation

Filesystem modification made on the terminal (CRUD) should not affect other concurrent sessions.

## Non-Functional Requirements

Table 4: Non Functional requirements

Made by the author by Muhammad Muslim using the help of copilot

ID

NAME

TEXT

NFR-1

General requirements

The honeypot must meet basic non-functional standards suitable for academic testing.

NFR1.1

Performance

NFR1.1.1

Log capture latency

Each login attempt and command input must be logged within 200 ms on a standard development machine.

NFR1.1.2

Log processing time

The provided analysis script must complete parsing 1,000 log entries in under 5 seconds.

NFR1.1.3

Quary speed

The database must support search queries on datasets of up to 10,000 logs with a response time of under 200 milliseconds.

NFR1.2

Security

NFR1.2.1

No outbound attacks

The system must be configured to strictly block any outbound traffic initiated from within the honeypot shell to prevent the platform from being used as a proxy for further attacks.

NFR1.2.2

System isolation

The honeypot must run in a vm or docker container with no access to the host system.

NFR1.2.3

Privacy compliance

Logs must contain only unsolicited attacker inputs; no legitimate user data should be captured.

NFR1.3

Scalability & capacity

NFR1.3.1

Log volume

The honeypot should handle at least 1,000 entries per session without errors.

NFR1.3.2

Concurrent sessions

The system must support up to 10 concurrent attacker sessions for demonstration purposes.

NFR1.4

Availability

NFR1.4.1

Uptime

The honeypot must run during designated lab sessions or testing periods, not 24/7.

NFR1.4.2

Backup & recovery

Manual backups of the json log file must be supported via file copy or script.

NFR1.5

System management

NFR1.5.1

Health checks

The honeypot should log basic errors (e.g., failed socket bind, write errors) to a log file.

NFR1.5.2

Alerting

No real \-time alerts required; summary outputs via script suffice.

NFR1.6

Usability

NFR1.6.1

Log accessibility

Logs must be readable and exportable in json format; csv output from analysis script is optional.

NFR1.6.2

Reporting time

Summary statistics for a log file (up to 1,000 entries) must be produced in under 10 seconds.

NFR1.7

Localization

NFR1.7.1

Time zones

Timestamps must be stored in utc using iso 8601 format. Optional: allow conversion to local time.

NFR1.8

Ethical compliance

NFR1.8.1

Research ethics

The system must only passively log unsolicited activity. No provocation or interaction allowed.

## Logical structure

There are three main components designed for this honey pot. Honeypot Core , the logging mechanism and the analysis of component. This design favors the simplicity for deploying this project. Without overwhelming the user with complex setup this will be setup in virtual machine or a docker to prevent unauthorized access to the host system and to cut the system off from the public network .

Table 2: Logical structure

Source: Made by the author by Muhammad Muslim.

Honeypot Core

Python (Paramiko), Docker

Listens on TCP port 2222 (mapped to 22) to emulate a standard SSH service. It manages the connection lifecycle, handles authentication, and captures raw keystrokes.

AI Engine

Google Gemini API, Python

Replaces static filesystem scripts. When an attacker executes a command eg. ls /var/www, the engine sends the context to the LLM and returns a generated directory listing, maintaining the illusion of a real server.

Logging Pipeline

Filebeat, Logstash/Ingest Node

Monitors local JSON log files in real time. It enriches raw data by adding GeoIP metadata (Country, City, Coordinates) and parses unstructured text into searchable fields before shipping to the database.

Data Storage

Elasticsearch

A NoSQL document store that indexes enriched logs. It supports high speed full text search and aggregation, allowing for complex queries required by the analysis dashboard.

Presentation Layer

React 18, Leaflet.js

A web based Single Page Application (SPA). It fetches data via REST API to display a real time "Attack Map" live log streams, and statistical charts e.g. top attacking IPs.

Analysis Agent

Python, Gemini API

A background worker that groups session commands and asks the AI to summarize the attacker's intent e.g. "The attacker is attempting to install a crypto miner" to display on the dashboard.

## Hierarchy Of Computerized Functions

The hierarchy of Pooh’s Honeypot is divided into distinct layers progressing from the basic network interaction and initialization of the honey pot to the capture and analysis of the reports.

**Honeypot Services Layer**: SSH honeypot (port 2222) and HTTP honeypot (port 8080) simulate vulnerable systems, capturing attacker connections, commands, and web requests. SSH supports 25+ Linux commands with filesystem simulation, while HTTP detects SQL injection, XSS, and directory traversal attacks.

**Data Processing**: Filebeat monitors log files, enriches entries with GeoIP data, and forwards to Elasticsearch for storage in time-series indices (honeypot-YYYY.MM.DD). Kibana provides web-based visualization and query interface.

**AI Analysis**: Log Summarizer generates educational explanations using Google Gemini API (with rule-based fallback), classifying attacks by type and severity. Filesystem Generator creates realistic directory structures based on natural language prompts.

**Backend API**: Flask REST API provides endpoints for log retrieval, real-time streaming (SSE), statistics aggregation, filesystem CRUD operations, AI-powered summaries, and configuration management (SSH banners, authentication modes, password lists).

**Frontend UI**: React dashboard with keypad authentication (1337 code), live log table, interactive attack map (Leaflet.js), filesystem explorer, AI chat assistant, and configuration panel. Real-time updates via Server-Sent Events.

Source: Made by the author by Muhammad Muslim (2025)

Figure 6: Hierarchy of computerized functions (Draw.io, 2025)

## Computerized System Work Flow

User (Student)**:** The student accesses the dashboard first by entering code 1337, then is presented with three options:

-   configuring honeypot settings
-   viewing live attack logs
-   designing decoy filesystems using AI generation or manually.

Each configuration change syncs with the system, and the student can continuously go between monitoring and customization.

Attacker Flow: The attacker scans for open ports and finds the honeypot active or a service active on ports 2222 (SSH) or 8080 (HTTP). For SSH attacks, they attempt to enter the honeypot by entering credentials and if they are granted access, they explore the ai generated filesystem, run commands, and attempt to download data. For HTTP attacks, they send malicious payloads like SQL injection or XSS attempts. The system responds with realistic but decoy data, making the attacker believe they've compromised a real target.

System Flow: The system initializes all the services required for the honeypot. It constantly waiting for attacks, capturing all the interactions, enriches logs with geographic information, and stores the data in Elasticsearch. If AI is enabled, it generates student friendly logs and attack summaries. All of this data is presented on the dashboard.

Key Interactions: Configuration data flows from user to system, attack data flows from attacker to system, and processed logs with AI explanations flow from system to user. The attacker receives simulated responses from the system, creating a realistic but safe deception environment

Source: made by the author by Muhammad Muslim

_Figure 6: Activity diagram (Draw.io, 2025)_

### Data flow of the computerized function

The level 0 data flow diagram provides a high level overview of the Honeypot as a unified system. Three actor interact with the platform: Students use the system for educational purposes by submitting configuration changes, designing filesystem structures, and querying attack data in return, they receive attack logs, statistical analytics, AI-generated summaries, and real-time security alerts. Attackers unknowingly interact with the honeypots by sending SSH connection attempts, HTTP requests, and executing commands the platform responds with realistic SSH/HTTP responses and simulated filesystem interactions to maintain the deception. System Administrators manage the infrastructure by issuing Docker commands and service restarts, while monitoring system health metrics and error logs. This diagram establishes the system boundary and shows all data crossing into and out of the platform without revealing internal operations.

Source: Made by the author by Muhammad Muslim

Figure 7: Data flow level: 0

The Level 1 Diagram breaks down the platform into seven internal processes and six data stores. P1 (Capture Attacks) receives malicious traffic from attackers and logs it to D1 (Honeypot Logs Directory) as raw JSON files. P2 (Process & Enrich Logs) reads these files, adds GeoIP location data, and stores enriched records in D2 (Elasticsearch), which serves as the central data repository. P3 (Generate Analytics) queries Elasticsearch when students request statistics, using D3 (Cache) for performance optimization, and delivers aggregated charts and metrics. P4 (AI Analysis) processes log data to generate educational summaries using Google Gemini API, storing results in D4 (AI Summary Storage) for future reference. P5 (Manage Configuration) handles student-submitted honeypot settings, persisting them in D5 (Configuration Database) and sending reload signals to P1 to apply changes without system restart. P6 (Manage Filesystem) maintains the simulated directory structure in D6 (Filesystem State JSON), responding to both student design operations and attacker navigation requests. P7 (Stream Real-time Updates) continuously monitors Elasticsearch for new entries and pushes them to student dashboards via Server-Sent Events. This decomposition reveals how data flows between processes through data stores, showing the complete journey from attack capture to student visualization.

Source: Made by the author by Muhammad Muslim

Figure 8: Data flow level: 1

## Conceptual Object Model

AttackLog is the main table, which records every attack attempt on the honeypots. Each attack is linked to an AttackerProfile that tracks a single attacker by their IP address, one attacker can create many attack logs. When attackers execute commands during an SSH sessions, those commands are stored in the CommandHistory table, where each attack log can have multiple command excution entries. The system's configuration is changed and managed through HoneypotConfiguration, which is linked to FilesystemState, every configuration uses one specific filesystem setup. The filesystem itself is built from FilesystemNode entries that represent files and folders in a tree like structure, where every node can be the parent of other nodes (folders contain files and subfolders). The AISummary table finds patterns across multiple attack logs to generate simple summaries, though it doesn't have a direct database link to individual logs. Finally, SystemMetrics exists to monitor the health and performance of the services. These relationships make sure that all attack logs are properly managed for students to analyze while keeping the integrity of the data.

_Figure 8: ERD diagram (Draw.io, 2025)_

### Data Collection Policy:

The honeypot will be designed only to log only unsolicited connection attempts to ensuring that no internal or private user traffic is recorded. The data collection framework will follow the following specifications:

Logged Data Points**:** The honeypot will record and store the following metadata for every interaction:

Source IP address and Port.

-   Authentication credentials (username/password) attempting to access the system.
-   Full command text entered at the simulated prompt or HTTP requests containing potential vectors like SQL injection or XSS.
-   Timestamps synchronized to UTC

Log Storage and Pipeline:

-   Logs will be generated in JSON format following the elastic common schema (ECS) standard to ensure consistency.
-   While logs will initially be written to the local /var/log/honeypot/ directory, the architecture will utilize Filebeat to forward this data to an Elasticsearch database.
-   This approach enables the honeypot to store thousands of logs with millisecond search speeds, instead of relying solely on static local files.
-   To maintain beginner friendly implementation for educational purposes, data will be stored without encryption at rest, and the API will operate without HTTPS/TLS by default

## System States And Processes

The system states and processes define the operational lifecysle of the system it defines the state that the systems can go into or operate in.

Possible States:

Stopped: The service is halted and is not accepting any connections

Listening: When the service is active and the awaiting connections on port 22

Session Active: An attacker is currently connected to the SSH shell or sending HTTP requests.

Prompting credentials: The service requesting user and pass input from the client

Simulating shell: The honeypot is presenting a fake shell

Logging data: The data from the attacker is being logged

Analyzing logs: The system is generating a log summary or creating a dynamic filesystem structure via the LLM.

Process and functioning:

1.  **Initialization:** The admin manually initiates the service from the terminal on a VM or a docker the honeypot transitions from the stopped state to listening.
2.  **Connection establishment**: An external attacker connects to the honeypot configured IP address on port 22. The honeypot detects this connection and then performs another transition
3.  **SSH banner and creds prompt:** The honeypot will display an SSH banner so the attacker thinks its an actual command line this would switch the state to prompting credentials
4.  **Login attempt capture:** The attacker will enter the creds. These creds are immediately captured and logged, causing a small window of transitioning into logging data
5.  **Fake Shell interaction:** Once the attacker will be able to log in which will enter the attacker to the simulating shell state**.**
6.  **Command input capture:** In this stage whenever the attacker enters any command it is logged as it is with timestamps and the IP. The honeypot sustains the Simulating Shell state, continuously accepting input without command execution
7.  AI Analysis: If the user requests an explanation, the system enters AI Processing to send data to the AI model and return a summary or generate a new filesystem context.
8.  **Connection termination:** This stage is once the attacker disconnects and the honeypot goes back into the listening state
9.  **Shutdown:** Once the admin terminates the service it goes from whatever state it is to shutdown.

## Formal description of calculations

The calculation for this system is mainly based around data acquisition, formatting and subsequent statistical summarization of attacker activity. The main calculations is systematically capturing specific data points for each detected network event and structuring them into a consistent JSON format for storage.

**Data Point Capture and Structuring (Logging):**

The honeypot records specific data points for every detected network event the python login module automatically time stamps each entry.

**Connection Metadata:** For SSH, Source IP and Port are extracted from client addresses. For HTTP (e.g., web\_honey.py), Source IP, Method, Path, and Headers are captured from the Flask request object.

**Interaction Data:** SSH interactions capture User and Pass using the function emulated shell.

def emulated\_shell(channel, client\_ip): channel.send(b'corporate-jumpobox2$') command = b""

while True: char = channel.recv(1)

if not char: # Handle connection closed

channel.close()

break

if char == b'\\x08' or char == b'\\x7f': # Backspace or Delete if command: # If command buffer is not empty command = command\[:-1\] channel.send(b'\\x08 \\x08') # Erase character on terminal # If command buffer is empty, do nothing (ignore backspace) elif char == b'\\r': # Enter key

channel.send(char) # Echo the \\r character itself

processed\_command = command.strip() # Log every command attempt, even empty ones

creds\_logger.info(f"Client IP: {client\_ip} - Command: {processed\_command.decode(errors='ignore')}")

if not processed\_command: # Empty command (only Enter was pressed) channel.send(b'\\n') # Completes the \\r\\n sequence for a new line elif processed\_command == b'exit':

response = b'\\n Goodbye!\\n' channel.send(response)

channel.close() break # Exit loop, do not send prompt else: # Command needs processing handler = COMMANDS.get(processed\_command) if handler: output = handler() response = b"\\n" + output + b"\\r\\n" else:

response = b"\\n" + processed\_command + b": command not found\\r\\n" channel.send(response)

\# Common actions for commands that don't exit the loop:

\# (Send prompt and clear command buffer) channel.send(b'corporate-jumpobox2$') command = b"" else: # Regular character channel.send(char) # Echo regular character command += char # Add to command buffer

Moreover the commands can be configured to whatever the user wants them to be. As the tools keep changing so do the commands thus in the emulated shell it is important to have the latest commands to keep up with the latest methodologies the attackers might be able to use to be able to learn better from them. (Figure 9)

_Figure 9: Command handler_

The logs area stored in two files and they change as they reach their capacity and the files follow the schemes of audits.log and cmd\_audit.log. One logs all the connection attempts and requests made the other follows the commands entered the shell.

_Figure 10: Logic for logging_

# SOFTWARE IMPLEMENTATION

## Classification and coding system

The architecture of this system was kept modular with the idea of making it easy to deploy in mind due to the nature of the honeypot. This design prioritizes ease of deployment, clear logging, and fundamental analysis of attacker interactions.

_(Here_ (Jule, 2025) _was used to work with the repository to specify the event type classification a prompt like “Hey can you identify the states and the type of classification of event that exist for this repository” the information given out was too technical hence this is a simplified version)_

1.  Event Type Classification:

Events detected by the honeypot are classified using specific codes to denote their nature,

facilitating easier filtering and analysis of logs.

-   -   **CONN\_INIT** (Connection Initiated): Indicates a new TCP connection or UDP packet received on a monitored port. Data captured: Timestamp, Source IP, Source Port, Destination Port, Protocol.
    -   **AUTH\_ATTEMP**T (Authentication Attempt): Logs an attempt when attacker enters creds. Data captured: Timestamp, Source IP, Username, Password (if provided), Protocol of emulated service.
    -   AUTH\_SUCCESS\_EMU (Emulated Authentication Success): Denotes a 'successful' login to an emulated service. Data captured: Timestamp, Source IP, Username used.
    -   AUTH\_FAILURE\_EMU (Emulated Authentication Failure): Marks a failed login attempt to an emulated service. Data captured: Timestamp, Source IP, Username attempted.
    -   INPUT\_RECV (Input Received): Records data or commands received after an emulated authentication or on an open listener. Data captured: Timestamp, Source IP, Received Data/Command.

1.  Data Field Coding and Formatting:

Consistent data field coding and formatting ensure uniformity in the logged information, aiding parsing and analysis.

-   -   **Timestamp**: Captured automatically by Python's logging module, typically formatted

as YYYY-MM-DD HH:MM:SS,ms.

-   -   **IP Addresses**: Recorded in standard IPv4 dotted-decimal notation (e.g., 192.168.1.1).
    -   **Port Numbers**: Stored as integer values.
    -   **Interaction Dat**a (Username, Password, Command\_Text, HTTP

Path/Method/Headers): Captured as plain-text string literals, representing the exact input or details received.

Log Format: Entries are written as plain-text lines, typically including the timestamp, log level (e.g., INFO, ERROR), and the formatted message containing the captured data.

## Input Data Specification

Input data for "Pooh's Honey Pot" primarily originates from external attacker interactions with the emulated services. The system is designed to capture these inputs verbatim for logging and subsequent analysis.

SSH Connection Request:

-   Source: External attacker client.
-   Data: Source IP address (IPv4), Source port number.
-   Protocol: TCP/IP, followed by the initial SSH handshake sequence.

SSH Username Input:

-   Source: External attacker client (transmitted via the emulated SSH terminal).
-   Data: An arbitrary string provided by the attacker for username.
-   Validation: No internal validation or authentication is performed; the input is captured as-is.

SSH Password Input:

-   Source: External attacker client (transmitted via the emulated SSH terminal).
-   Data: An arbitrary string provided by the attacker for password.
-   Validation: No internal validation or authentication is performed; the input is captured as-is.

SSH Command Input:

-   Source: External attacker client (transmitted via the simulated fake shell).
-   Data: An arbitrary line of text entered by the attacker.
-   Validation: No internal command execution occurs; the input is captured verbatim.

HTTP Request:

-   Source: External attacker client (web browser, automated scanner, script).
-   Data: HTTP Method (GET, POST, etc.), Requested Path, HTTP Headers, and optionally Request Body/Form Data.
-   Protocol: HTTP/1.0, HTTP/1.1.
-   Validation: All incoming request components are captured as-is, without validation or processing beyond parsing.

## Output Data Specifications

The primary outputs of "Pooh's Honey Pot" are its structured log files, which serve as the raw data for subsequent analysis, and any reports generated from this analysis.

1.  **Log Files (Plain Text):**

-   -   Format: Plain-text files where each line represents a distinct log entry.

Content:

-   -   -   -   audits.log (SSH): Contains log entries for SSH connection initiations and authentication attempts (e.g., Client IP: 127.0.0.1 - New SSH connection., Client IP: 127.0.0.1 - User: root, Pass: password).
            -   cmd\_audit.log (SSH): Stores commands entered by attackers in the emulated SSH shell (e.g., Client IP: 127.0.0.1 - Command: ls).
            -   http\_honeypot.log (HTTP): Records details of incoming HTTP requests (e.g., 2025-06-11 18:44:06,760 - INFO - Request from IP: 127.0.0.1 - Method: GET - Path: / - Headers: {...}).

-   -   Location: Stored on the local file system of the machine hosting the honeypot.
    -   Management: Utilizes RotatingFileHandler for automatic log rotation to manage file size.

1.  **Analysis Report (Output of Python Script):**

-   -   Format: Typically presented as standard console output (text-based); can be extended to generate other formats (e.g., CSV, basic HTML) by an analysis script.

Content:

-   -   -   Total number of unique connections/requests observed. o A ranked list of the top source IP addresses, including their respective counts. o A ranked list of the top attempted usernames (from SSH logs), including counts.
        -   A ranked list of the top commands entered (from SSH logs), including counts. o A ranked list of the top HTTP paths accessed (from HTTP logs), including counts.

Any other derived summary statistics or alerts based on the defined "Formal Description of Calculations."

## Database Project

The "Pooh's Honey Pot" service is mainly made for data collection and logging of attacker interactions, rather than complex data management requiring a traditional relational database management system (RDBMS). Instead, the project's "database" is conceptually defined by the structured schema of its log entries, which are saved to local files. The system focuses on capturing detailed forensic information about network probes and attacker behaviors.

**Conceptual Log Data Structure:**

**Column Name**

**Data Type**

**Description**

log\_id

UUID String

Unique identifier for the log entry (generated by the logging system).

timestamp

ISO8601

Timestamp

String

The precise date and time (UTC) when the event was recorded by the honeypot (e.g., YYYY-MMDDTHH:MM:SS.sssZ).

event\_code

Predefined

Code String

A code classifying the type of event (e.g., CONN\_INIT, AUTH\_ATTEMPT, INPUT\_RECV). This refers to the 'Event Type Classification' for more details.

severity\_code

Predefined

Code String

A code indicating the assessed severity of the event

(e.g., SEV\_INFO, SEV\_WARN, SEV\_ALERT). This refers to 'Log Severity Levels' for details.

source\_ip

IPv4/IPv6

Address String

The IP address of the entity that initiated the connection or interaction.

source\_port

Integer (0-

65535)

The port number on the source machine from which the connection originated.

destination\_ip

IPv4/IPv6

Address String

The IP address of the honeypot interface that received the interaction.

destination\_port

Integer (065535)

The port number on the honeypot that was targeted by the interaction.

username\_attempted

Text (UTF-8)

If an authentication attempt occurred on an emulated service, the username provided. Null otherwise.

password\_attempted

Text (UTF-8)

If an authentication attempt occurred on an emulated service, the password provided. _Note: In real systems, this should be handled securely._ Null otherwise.

input\_data\_text

Text (UTF-8)

Any textual data or commands sent by the interacting entity, especially after (emulated) authentication. Null if data is binary or not applicable.

input\_data\_hex

Hex-Encoded

String

A hexadecimal representation of any binary data received, or the raw payload if input\_data\_text is not appropriate. Null otherwise.

http\_method

String

For interactions with an emulated HTTP service, the HTTP method used (e.g., "GET", "POST"). Null otherwise.

http\_uri

String

For interactions with an emulated HTTP service, the

Uniform Resource Identifier requested. Null otherwise.

http\_user\_agent

String

For interactions with an emulated HTTP service, the User-Agent string provided by the client. Null otherwise.

session\_id

UUID String

A conceptual identifier to group related events within a single interaction session (e.g., multiple commands after one login).

**Storage mechanism:**

The system uses local file based storage for its logs. Python's logging module, configured with RotatingFileHandler, is used to write these structured log entries to specific plain text files and manage their size and rotation.

-   audits.log: For SSH connection initiations and authentication attempts.
-   cmd\_audit.log: For commands entered by attackers in the emulated SSH shell.
-   http\_honeypot.log: For details of incoming HTTP requests.

_While the project's documentation states logs are saved in a structured JSON format, the current implementation uses a logging formatter that outputs plain text._

## Information processing

**Data Collection & Input Processing:** The information process begins once an attacker tries and connects to the honey pot. **:** The honeypot initializes listeners on designated ports (e.g., SSH, HTTP), acting as the initial point of data capture. Upon connection or interaction, the system directly captures raw input, including:

Source and Destination IP addresses and Ports.

Timestamps of events.

Submitted SSH usernames and passwords.

Entered SSH commands.

HTTP request methods, paths, and headers

Figure 9: Logs view

_Figure 12: Http\_honeypot.log_

At this point in the development the user is able to view the log file in the folder this honeypot is ran in..

# CONCLUSION

The "Pooh's Honey Pot" project delivers a foundational, low-interaction honeypot designed mainly for educational purposes and the practical study of cybersecurity threats. Through its simple architecture, the system effectively emulates both SSH and HTTP services, acting as a decoy to lure and observe attacker interactions without exposing real systems.

A key achievement of the project lies in its robust information processing capabilities, which meticulously capture and log critical details of each interaction, including connection metadata, authentication attempts, commands entered, and HTTP request specifics. While the current implementation utilizes plain-text log files managed by Python's logging module, a clear conceptual data structure has been defined, laying the groundwork for more advanced structured logging (e.g., JSON) and future database integration. This focus on comprehensive, structured logging is vital for the subsequent statistical analysis of attacker behaviors, enabling insights into common attack methodologies, frequently targeted resources, and overall threat patterns.

As a beginner-friendly honeypot, "Pooh's Honey Pot" intentionally maintains a simplified design, with features such as unencrypted logs. This approach ensures accessibility for learning and understanding core honeypot principles. While it does not include advanced features like complex relational database management, real-time analytics, or sophisticated threat intelligence feeds, it provides a solid platform for initiating studies into deception technology and network security monitoring. The project serves as a valuable tool for gaining practical experience in cybersecurity, demonstrating how even a simple honeypot can yield significant educational and intelligence benefits.

# Bibliography

Żatuchin, D. (2025). _https://eek.ee._ Retrieved from eek.ee: https://eek.ee/download.php?t=kb&dok=p1ipsank1rcuumnu143sce1fd93.pdf

Anon. (2020). _Cowrie_. Retrieved from Github: https://github.com/cowrie/cowrie

Anon. (2020). _tpotce_. Retrieved from Github: https://github.com/telekom-security/tpotce

Connor Nelson, & Yan Shoshitaishvili. (2024). PWN The Learning Curve: Education-First CTF Challenges. _SIGCSE 2024 - Proceedings of the 55th ACM Technical Symposium on Computer Science Education._ Arizona : 2.

(2024). _Deception Technology Service Growth Opportunities and Market Forecast 2025-2033: A Strategic Analysis._ Synergy Global Partners.

_deception-technology-market-102220_. (2025, November 10). Retrieved from fortunebusinessinsights: https://www.fortunebusinessinsights.com/deception-technology-market-102220

Dilshoda, Q., & Gulonora , A. (2007). Analysis of Methods of Attracting Attackers in the Honeypot. _ACM_.

Fdhila, M. B. (2023). _A comparison of searching data with, and without Elasticsearch in a SQL database._ Retrieved from urn.kb.se: https://urn.kb.se/resolve?urn=urn:nbn:se:mdh:diva-63314

(2025). _Global Deception Technology Market._ Market research firms.

Google. (2025). _gemini.google.com_. Retrieved from gemini.

Hwee- Kam, K., & Pairin , K. (2019). Enhancing Student Learning in Cybersecurity Education using an Out-of-class Learning Approach. _Journal of Information Technology Education: Innovations in Practice_, 1-44.

Kuriakos, A. A. (2025, April 9). _Leveraging LLMs for Smarter Anomaly Detection in IT Operations._ Retrieved from algomox: https://www.algomox.com/resources/blog/anomaly\_detection\_llm\_it\_operations/

Martin, L. (2025). _cyber-kill-chain_. Retrieved from lockheedmartin: https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html

Moric, Z. (2025). Advancing Cybersecurity with Honeypots and Deception Strategies. _Informatics_. Retrieved from https://www.mdpi.com/2227-9709/12/1/14

Nagvekar, P. V., Syaamantak Das, & Sridhar Iyer. (2025). _Teaching log data analysis in Indian cybersecurity classrooms: a mixed-methods study of pedagogical challenges and learner difficulties._ Frontiers Media.

Spitzner, L., Addison Wesley, & Buster. (2002). _Honeypots: Tracking Hackers._ Addison Wesley Professional.

Suastegui, L. (2024). _cybersecurity-honeypots-explained_. Retrieved from securityblue: https://www.securityblue.team/blog/posts/cybersecurity-honeypots-explained

Sweller, J. (1988 ). Cognitive Load During Problem Solving: Effects on Learning. 257–285.

Vaideeswaran, N. (2025, January 16). _honeypots_. Retrieved from crowdstrike: https://www.crowdstrike.com/en-us/cybersecurity-101/exposure-management/honeypots/

Xin, Q. (2024). Hybrid Cloud Architecture for Efficient and Cost-Effective Large Language Model Deployment. _Journal of Information Systems and Informatics_ .