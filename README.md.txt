# AI-Powered Interview Question Generator & Evaluator

## Overview

This project implements a multi-agent AI system using **LangChain** and **Azure OpenAI** to automate interview workflows.
The system reads a job description, generates role-specific questions, evaluates candidate answers, and produces a structured hiring recommendation.

## Features

* Multi-agent AI workflow (4 agents)
* JD analysis & structured extraction
* Interview question generation
* Candidate answer evaluation
* Final hiring recommendation
* Session memory handling
* Structured JSON outputs

## Architecture

JD → JD Analyzer → Question Generator → Answer Evaluator → Hiring Recommendation

## Tech Stack

* Python
* LangChain
* Azure OpenAI
* Pydantic

## How to Run

1. Install dependencies:
   pip install -r requirements.txt

2. Add Azure OpenAI credentials to environment variables.

3. Open and run the notebook:
   interview_system.ipynb

## Sample Outputs

Demo outputs are stored in the `/outputs` folder.

## Deliverables

* Notebook with agent workflow
* PPT architecture presentation
* Demo outputs

---

Built as an AI engineering multi-agent system demonstration.
