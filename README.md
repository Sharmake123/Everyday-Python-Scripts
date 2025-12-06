# 🐍 Python Automation Suite

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?style=for-the-badge&logo=opencv)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

A curated collection of Python scripts designed to automate daily tasks, handle media processing, and demonstrate Computer Vision capabilities. This repository contains tools for everything from tracking attendance using Face ID to merging PDFs and fetching real-time weather data.

## 📂 Project Overview

| Project | Description | Key Libraries |
| :--- | :--- | :--- |
| **🤖 AI Attendance System** | Real-time face recognition system that logs attendance to a CSV file with timestamps. | `cv2`, `face_recognition`, `numpy` |
| **⛅ Weather Fetcher** | CLI tool to get detailed real-time weather data for any city using WeatherAPI. | `requests`, `json` |
| **🗣️ Text-to-Speech** | Converts user text input into audible speech (offline). | `pyttsx3` |
| **📄 PDF Merger** | Utility to combine multiple PDF documents into a single file. | `PyPDF2` |
| **🖼️ Image Resizer** | script to rescale images by percentage while maintaining aspect ratio. | `cv2` |

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python installed. You will need to install the following dependencies:

```bash
pip install opencv-python numpy face_recognition requests pyttsx3 PyPDF2