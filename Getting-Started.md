# Getting Started

This page covers the basic setup needed to build and run the Snappy2027 software.

Snappy2027 is AUVic's ROS 2 software stack for the 2027 RoboSub competition cycle. The project uses **ROS 2 Humble** (See ROS2 page for more info) and is designed to run inside Docker for development and deployment.

---

## Development Setup

### Requirements

- Git
- Docker
- Docker Compose

The repository has not been tested on macOS development setup. (Should work)

### Clone the Repository

Clone the repository and switch to the `dev` branch:

```bash
git clone https://github.com/uvic-auvic/Snappy2027.git
cd Snappy2027
git checkout dev