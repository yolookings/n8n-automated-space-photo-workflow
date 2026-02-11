# n8n Automated Space Photo Workflow

## Overview

This project is an automated workflow built using **n8n** that sends a **space-related photo** to subscribers on a **daily schedule**.  
The workflow runs fully automatically without any manual intervention after activation.

The space images are fetched from **NASA's Astronomy Picture of the Day (APOD) API** and delivered via **Telegram**.

This project was created to fulfill **Assignment 8: Automated Space Photo Workflow**.

## Workflow Architecture

The workflow follows this sequence:

1. **Schedule Trigger**

   - Runs the workflow automatically at a fixed time every day

2. **HTTP Request**

   - Fetches space photo data from NASA APOD API

3. **Data Processing**

   - Extracts the image title, URL, and description

4. **Telegram Delivery**
   - Sends the space image to subscribers using a Telegram bot

---

## Documentation

**Open JSON File :**
[Daily NASA Space Image](/Daily%20NASA%20Space%20Image.json)

**Workflow**
![image](/img/workflow.png)

**Telegram Message**
![image](/img/message.png)

## NASA API Configuration

- **API Provider:** NASA Open APIs
- **Endpoint:** https://api.nasa.gov/
