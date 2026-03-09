# Image Format Converter 🖼️

A simple Python script to **convert all images in a directory into a specified format** (`png`, `jpeg`, `webp`, etc.) and **rename them with a prefix and sequence number**.

Example output:
`mac_1.webp`, `mac_2.webp`, `mac_3.webp`

---

## Features

* Convert images from **multiple formats** (`jpg`, `jpeg`, `png`, `webp`, `bmp`, `tiff`, `gif`)
* Convert to **any target format** (`png`, `jpeg`, `webp`)
* Automatically **rename files with prefix + number**
* Simple and lightweight
* Useful for **web optimization or batch processing**

---

# Project Structure

```
image-converter
│
├── convert_images.py
├── input_images
│     ├── image1.png
│     ├── image2.jpg
│
└── output_images
      ├── mac_1.webp
      ├── mac_2.webp
```

---

# Requirements

* Python 3.8+
* Pillow library

Install dependency:

```
pip install pillow
```

---

# How to Run

1. Place images inside the **input_images** folder.

2. Configure variables in the script:

```
input_dir = "input_images"
output_dir = "output_images"
target_format = "webp"
file_name_prefix = "mac"
```

3. Run the script:

```
python convert_images.py
```

Converted images will appear in the **output_images** folder.

---

# Setting up Python Virtual Environment (venv) on Windows

Creating a Python virtual environment helps isolate project dependencies.

## 1️⃣ Check if Python is installed

Open **Command Prompt** or **PowerShell** and run:

```
python --version
```

or

```
py --version
```

Example output:

```
Python 3.11.5
```

If Python is not installed, download it from:

https://python.org

Make sure **“Add Python to PATH”** is checked during installation.

---

## 2️⃣ Create a Project Folder

```
mkdir my_python_project
cd my_python_project
```

---

## 3️⃣ Create a Virtual Environment

```
python -m venv venv
```

This creates a folder named **venv**.

Project structure:

```
my_python_project
│
├── venv
```

---

## 4️⃣ Activate the Virtual Environment

### Command Prompt (cmd)

```
venv\Scripts\activate
```

### PowerShell

```
venv\Scripts\Activate.ps1
```

After activation the terminal will show:

```
(venv) C:\Users\YourName\my_python_project>
```

---

## 5️⃣ Upgrade pip (Recommended)

```
pip install --upgrade pip
```

---

## 6️⃣ Install Jupyter Notebook

Install Jupyter Notebook:

```
pip install notebook
```

Or install **Jupyter Lab**:

```
pip install jupyterlab
```

---

## 7️⃣ Start Jupyter

### Notebook

```
jupyter notebook
```

### Lab

```
jupyter lab
```

Your browser will open automatically.

---

## 8️⃣ Deactivate Virtual Environment

```
deactivate
```

---

# Typical Workflow

```
cd my_python_project
venv\Scripts\activate
jupyter notebook
```

