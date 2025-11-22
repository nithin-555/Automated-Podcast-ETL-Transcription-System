# Podcast Summary Data Pipeline Using Apache Airflow

An automated end-to-end data pipeline that downloads podcast episodes, transcribes audio content using speech recognition, and stores the results in a queryable SQLite database. Built with Apache Airflow for robust workflow orchestration and task scheduling.

## Project Overview

This pipeline automates the complete workflow of podcast data processing:
1. **Metadata Extraction** - Downloads and parses podcast RSS feeds (XML format)
2. **Database Storage** - Creates and manages SQLite database for structured data storage
3. **Audio Download** - Fetches podcast audio files via HTTP requests
4. **Speech-to-Text** - Transcribes audio using Vosk speech recognition engine
5. **Automated Scheduling** - Runs daily with independent task execution and error logging

## Why Apache Airflow?

While this pipeline could be built without Airflow, using it provides significant advantages:

- **Automated Scheduling** - Daily execution without manual intervention
- **Task Independence** - Each step runs independently with isolated error handling
- **Monitoring & Logging** - Built-in error logs and execution tracking for troubleshooting
- **Parallelization** - Tasks can run concurrently for improved performance
- **Cloud-Ready** - Easy deployment to cloud infrastructure (AWS, GCP, Azure)
- **Extensibility** - Simple to add advanced features like summarization, NLP analysis, or multiple podcast sources

## Architecture & Pipeline Stages

```
RSS Feed → XML Parser → SQLite DB → Audio Downloader → Vosk Transcription → Store Transcripts
```

### Stage 1: Metadata Extraction
- Downloads podcast RSS feed in XML format
- Parses XML to extract episode metadata (title, description, publish date, audio URL)
- Validates and structures data for storage

### Stage 2: Database Setup
- Creates SQLite database schema for podcast metadata
- Defines tables for episodes, transcripts, and metadata
- Implements efficient indexing for fast queries

### Stage 3: Audio Download
- Uses Python `requests` library to download audio files
- Implements error handling for network issues
- Manages local file storage

### Stage 4: Audio Transcription
- Integrates Vosk speech recognition engine
- Processes audio files to generate text transcripts
- Handles multiple audio formats

### Stage 5: Data Storage & Query
- Stores transcribed content in SQLite database
- Links transcripts to episode metadata
- Enables efficient querying and analysis



⭐ If you find this project helpful, please give it a star!

📧 For questions or feedback, feel free to open an issue or reach out directl
