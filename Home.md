# DLX Media Downloader Wiki

## Home

Welcome to the official Wiki for the **DLX Media Downloader** project!

This Wiki provides comprehensive documentation about the application, its features, setup instructions, user guides, development information, configuration details, and frequently asked questions.

**Sections:**

* [Getting Started](#getting-started)
* [User Guide](#user-guide)
* [Development](#development)
* [Configuration](#configuration)
* [FAQ](#faq)

For any questions or suggestions, please [open an issue](https://github.com/rohitto95/dlx-media-downloder/issues) on the main repository.

---

## <a name="getting-started"></a>Getting Started

### Prerequisites

Ensure you have the following installed:

* **Python 3.x:** [https://www.python.org/downloads/](https://www.python.org/downloads/)
* **pip:** (Installed with Python)
* **Node.js and npm:** [https://nodejs.org/](https://nodejs.org/)
* **Git:** [https://git-scm.com/downloads](https://git-scm.com/downloads)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd rohitto95-dlx--media-downloder
    ```
    *(Replace `<repository_url>` with your repository URL)*

2.  **Install Python dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Install Node.js dependencies:**
    ```bash
    npm install
    ```

4.  **Build CSS (and watch for changes):**
    ```bash
    npm run build:css
    ```
    *(Run in a separate terminal)*

5.  **Run the Flask application:**
    ```bash
    python app.py
    ```
    Access at `http://127.0.0.1:5000/`.

---

## <a name="user-guide"></a>User Guide

1.  **Paste YouTube URL** into the input field.
2.  Click **"Download Video"** (MP4) or **"Download Audio"** (MP3).
3.  Monitor the **status area** for progress.
4.  A **download link** will appear upon completion. Click to save.
5.  Use the **theme toggle** for light/dark mode.

**Troubleshooting:**

* **Invalid URL:** Verify the YouTube URL.
* **Processing Timed Out:** Try again later or with a shorter video.
* **File Not Found:** Report as an issue.

---

## <a name="development"></a>Development

### Contributing Guidelines

* Fork the repository.
* Create a branch for your changes.
* Submit a pull request.
* Follow coding styles and commit message conventions.
* Consider adding tests for new features.
* Discuss significant changes in an issue first.

### Project Structure