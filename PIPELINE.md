# Pipeline Documentation

## Overview
The Agent Teams pipeline runs four agents in sequence to collect, analyze, and report on data.

## Stages

### 1. Coordinator
- Reads `settings.json` to configure the pipeline
- Spawns sub-agents in order
- Manages shared state in `thoughts/`

### 2. Scraper
- Receives task config from coordinator
- Fetches raw data from the target source
- Writes raw output to `thoughts/raw.json`

### 3. Analyst
- Reads `thoughts/raw.json`
- Performs analysis and pattern detection
- Writes structured output to `thoughts/analysis.json`

### 4. Reporter
- Reads `thoughts/analysis.json`
- Generates final report
- Saves report as `download.html`

## Running

```bash
python agent-runtime/main.py --config settings.json
```
