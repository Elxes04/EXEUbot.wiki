# EXEUbot Configuration Guide

Welcome to the EXEUbot setup guide! This guide will help you configure and run your userbot using either Docker or a traditional Python environment. Choose the method that best suits your setup.

---

## Method 1: Using Docker

1. Clone the repository:
   ```bash
   git clone https://github.com/EXE-Official/EXEUbot
   ```

2. Navigate to the project directory:
   ```bash
   cd EXEUbot
   ```

3. Update the credentials and settings in the `config.ini` file. Make sure to edit it with your specific configuration.

4. Build the Docker image:
   ```bash
   sudo docker build -t exeubot:1.30 .
   ```

5. Run the Docker container:
   ```bash
   sudo docker run --rm exeubot:1.30
   ```

---

## Method 2: Without Docker

1. Clone the repository:
   ```bash
   git clone https://github.com/EXE-Official/EXEUbot
   ```

2. Navigate to the project directory:
   ```bash
   cd EXEUbot
   ```

3. Update the credentials and settings in the `config.ini` file. Make sure to edit it with your specific configuration.

4. Install **pipx** (required for Python package management):
   - Follow the installation guide: [pipx Installation Guide](https://pipx.pypa.io/stable/installation/)

5. Install **poetry** (used for dependency management):
   - Follow the documentation: [Poetry Documentation](https://python-poetry.org/docs/)

6. Install dependencies using poetry:
   ```bash
   poetry install
   ```

7. Run the bot by executing the `main.py` file:
   - On Linux/macOS:
     ```bash
     python3 main.py
     ```
   - On Windows (PowerShell):
     ```powershell
     python main.py
     ```

---

You are all set! If you encounter any issues, feel free to check the [EXEUbot GitHub repository](https://github.com/EXE-Official/EXEUbot) for additional support or open an issue.