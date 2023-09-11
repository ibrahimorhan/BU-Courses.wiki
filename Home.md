Welcome to the user documentation for your TeamCity project. This guide is designed to help you understand and effectively use the various build types and configurations within the project.

## Table of Contents

- [Introduction](#introduction)
- [Train Build](#train-build)

## Introduction

Before you start using the build configurations, it's essential to have a basic understanding of the TeamCity project's purpose and how to navigate this documentation.

### Project Overview

The TeamCity project is a continuous integration and continuous delivery (CI/CD) system designed to automate and streamline your software development and deployment processes. It includes several build types, each serving a specific purpose.

### How to Use this Documentation

This documentation is organized by different build types. You can click on the links in the table of contents to jump to specific sections for each build type. Each section provides details on the configuration and usage of that build type.

## Train Build

The "Train Build" is one of the build types within this project, specifically designed for training machine learning models.

### Configuration Details

- **Name:** Train Build
- **Parameters:**
  - `batch-size`: The batch size used during training (default: 64).
  - `checkpoint`: The path to the checkpoint file (default: yolov8m.pt).
  - `imgsz`: The image size used during training (default: 640).
  - `experiment-name`: The name of the experiment (default: new-dataset).
  - `data-path`: The path to the data file (default: googletanks.yaml).
  - `env.MLFLOW_TRACKING_URI`: The MLflow tracking URI (default: file:///home/lindedigital/projects/yolov8/experiments/).
  - `run-name`: The name of the run (default: First_Run).
  - `epochs`: The number of training epochs (default: 100).
  - `yaml`: The YAML configuration file (default: yolov8m.yaml).
  - `env.CUDA_VISIBLE_DEVICES`: The CUDA visible devices (default: 1).

### Usage Instructions

To use the "Train Build," follow these steps:

1. Access the TeamCity project interface.
2. Navigate to the "Train Build" configuration.
3. Customize the build parameters as needed, adjusting batch size, checkpoint, image size, and other relevant settings.
4. Initiate the build to start the training process.

Please note that specific values for parameters can be customized to meet your project's requirements.

## Feedback and Support

If you have questions, encounter issues, or need further assistance, please don't hesitate to reach out. You can report problems or seek support in the project's [GitHub Issues](https://github.com/your-project-repo/issues) section.

Thank you for using the TeamCity project, an
