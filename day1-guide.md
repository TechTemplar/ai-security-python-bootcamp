# AI Security Python Bootcamp - Day 1 Guide

## Setup (one-time, ~10-15 min)
1. Install Python 3.12+ from https://python.org (Windows: check “Add Python to PATH”).
2. Install VS Code + the official Microsoft Python extension.
3. Open a terminal and run: `python --version` (or `python3 --version`).
4. Create a folder `ai-sec-bootcamp` and place `day1.py` inside it.

## Concept (security lens)
Variables store data. Strings hold text such as attack payloads, prompts, or model responses.  
`print()` shows output. `len()` returns length.  
You will use these constantly when inspecting or mutating inputs for AI security tests.

## Exercise
Open `day1.py`, run it (`python day1.py`), then modify the payload string to a different prompt-injection attempt and re-run.

## Comprehension Check (reply in chat)
1. What does `len(payload)` do?
2. What was the length of your modified payload?
3. Why might a security tester care about string length or case when testing AI apps?

## Baseline Questions (answer once)
1. Have you ever written or modified any code (even scripts, PowerShell, batch, SQL)? If yes, what?
2. Can you explain what a variable, a list/array, and a function are (in any language or plain English)?
3. What do you already know about LLMs, prompt injection, or AI security risks in apps?
