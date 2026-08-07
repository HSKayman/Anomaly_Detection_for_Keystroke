
# Intern Project: Anomaly Detection through Keystroke & Tap Dynamics

This repository contains the code and resources for an anomaly detection project implemented at Krontech. The project focuses on keystroke and tap dynamics, using machine learning algorithms for detection.

## Project Overview

The product developed through this project has evolved into a service offered by Krontech. It addresses the question of whether employees are using the keyboard themselves on their assigned computers. The system demonstrates robust responsiveness to internal security threats and offers insights into the computer activities of users whose company security is accessed by third-party applications.

## My Role

In my role in this project, the primary objective was to ascertain the feasibility of the concept. I conducted a study involving five individuals, employing machine learning algorithms to validate its functionality. The process spanned two months and involved the following steps:

1. Data collection by recording keyboard activities
2. Data crawling
3. Dataset analysis
4. Creation, training, and testing of a machine learning algorithm

The successful outcome was then presented.

## Future Work

This project is ongoing, and future updates will be committed to this repository as they become available.

## Repository Structure

| Path | Description |
|------|-------------|
| `Anemoly_Dedection.ipynb` | Elliptic Envelope anomaly detection on simulated keystroke-like blobs |
| `Anemoly_Dedection_via_Real_Data.ipynb` | Anomaly detection on real (masked) keystroke/tap dynamics |
| `Pratice_Of_Keystroke_Analysis.ipynb` | Exploratory analysis of the DSL Strong Password keystroke dataset |
| `Document/` | Supporting project documents |
| `Week_I.pptx`, `Week_II.pptx`, `Week_IV.pdf` | Weekly presentation / report materials |

## Methods

Primary outlier/anomaly techniques explored include Elliptic Envelope and related statistical detectors on hold-time / digraph (DD/UD) keystroke features.
