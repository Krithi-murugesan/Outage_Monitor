🚨 Multi-Cloud Agentic Outage Monitor

An autonomous AI system built with CrewAI and Python that proactively monitors the status of major cloud and data platforms. It uses a multi-agent orchestration workflow to scrape status pages, analyze incidents, and dispatch real-time SMS alerts via Twilio.

🎯 Project Overview

In a modern DataOps environment, platform downtime (Snowflake, AWS, Azure, etc.) can break critical pipelines. This project automates the monitoring of these platforms using LLM-powered agents that can distinguish between "noise" (minor maintenance) and "critical outages" (system down).

Supported Platforms:

Data: Snowflake, Informatica IDMC, Qlik Cloud

Cloud: AWS, Azure, Google Cloud

🤖 The Crew (Multi-Agent Architecture)

The system utilizes four specialized agents to handle the incident lifecycle:

Multi-Cloud Monitor: Uses a custom BaseTool to scrape and extract raw status data.

Incident Analyzer: Filters out low-priority logs and identifies meaningful region-level issues.

Decision Engine: Acts as a logic gate to determine if an immediate alert is required.

SMS Notifier: Manages stateful communication to ensure alerts are sent without duplicates.

🛠️ Tech Stack

Orchestration: CrewAI

LLM: OpenAI GPT-4o / GPT-4

Scraping: BeautifulSoup4 & Requests

Alerting: Twilio SMS API

Environment: Python 3.10+, Pydantic (Class-based BaseTools)

🚀 Getting Started

1. Prerequisites
   
An OpenAI API Key

A Twilio Account (Account SID, Auth Token, and a Twilio Phone Number)

Python 3.10 or higher installed

2. Installation
   
Bash
# Clone the repository
git clone https://github.com/Krithika-Murugesan/cloud-outage-monitor.git
cd cloud-outage-monitor

# Install dependencies
pip install -r requirements.txt

3. Configuration
   
Create a .env file in the root directory and add your credentials:

Plaintext
OPENAI_API_KEY=sk-...
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1234567890
ADMIN_PHONE_NUMBER=+19876543210

4. Usage
   
Run the main monitoring script:

Bash
python Outage_Monitor.py
The system will check all platforms every 2 minutes and alert you only when a new incident is detected.

🏗️ Key Features

Class-Based Tooling: Implements BaseTool for strict type-safety and Pydantic validation.

Stateful Alerting: Uses an internal tracking mechanism to prevent "alert fatigue" by never sending the same outage notification twice.

Autonomous Logic: The Decision Engine ensures that human-readable summaries are generated rather than raw, unformatted logs.
