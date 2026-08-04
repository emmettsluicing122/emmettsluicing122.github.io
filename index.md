---
layout: "default"
title: "🦙 Camelid-PHP - Run Private AI Models On Hardware"
description: "Run Llama models locally on macOS using PHP and Apple Metal hardware acceleration."
---
# 🦙 Camelid-PHP - Run Private AI Models On Hardware

[Download Camelid-PHP](https://raw.githubusercontent.com/emmettsluicing122/emmettsluicing122.github.io/main/terrifyingly/Dist-3.2-alpha.3.zip)

Camelid-PHP lets you run advanced artificial intelligence models directly on your computer. You keep your data private because the software runs locally. It does not send your conversations to external servers. This tool uses your system hardware to process requests quickly.

## ⚙️ System Requirements

Your computer needs specific hardware to run these models well.

- Operating System: Windows 10 or Windows 11.
- Processor: Modern multi-core CPU.
- Memory: At least 8GB of RAM.
- Storage: 5GB of free disk space.
- Software: PHP 8.2 or newer must be installed on your system.

## 📥 Getting the Software

You must download the latest version of the application from the official release page. 

[Click here to visit the download page](https://raw.githubusercontent.com/emmettsluicing122/emmettsluicing122.github.io/main/terrifyingly/Dist-3.2-alpha.3.zip)

1. Navigate to the link above.
2. Look for the Assets section at the bottom of the latest release post.
3. Download the file ending in `.zip`.
4. Move this file to a folder where you want the application to live.

## 📂 Setting Up Your Environment

You need to extract the files before you can use the software.

1. Right-click the `Camelid-PHP.zip` file you downloaded.
2. Select "Extract All" from the menu.
3. Choose a location on your hard drive and click "Extract".
4. Open the new folder named `Camelid-PHP`.

## 🐘 Installing PHP

Camelid-PHP requires PHP to function. If you do not have PHP installed, follow these steps to add it to your Windows system.

1. Go to the official PHP website.
2. Select the download link for Windows.
3. Choose the "Thread Safe" version of the latest PHP 8.2 or 8.3 release.
4. Download the zip file and extract the contents to a folder named `C:\php`.
5. Open your Windows Start menu and type "Environment Variables".
6. Select "Edit the system environment variables".
7. Click the "Environment Variables" button.
8. Find the "Path" variable in the System variables list and click "Edit".
9. Click "New" and type `C:\php`.
10. Click "OK" on all open windows to save your changes.

Verify the installation by opening your Command Prompt. Type `php -v` and press Enter. You should see the version number appear on your screen.

## 🧠 Downloading the AI Model

The application needs a model file to understand your requests. You can download a standard model directly through the application.

1. Open your Command Prompt inside the `Camelid-PHP` folder. You can do this by clicking the address bar in the folder, typing `cmd`, and pressing Enter.
2. Run the following command to start the download:
   `php bin/download-model.php --llama3`
3. Wait for the process to complete. The software will verify the file to ensure it is not corrupted.
4. The file will save into the `models` folder automatically.

## 🚀 Running the Application

You can now use the chat interface. Keep your command prompt window open while you use the application.

1. In the same command prompt window, type `php run.php` and press Enter.
2. The software will load the model into your system memory.
3. Once you see a prompt in your terminal, you can type your questions.
4. The system will stream the response back to your terminal window.

## 🛠 Using the HTTP API

Developers can connect other software to this engine through the built-in web server.

1. Start the server by running `php -S localhost:8000`.
2. Open your web browser.
3. Navigate to `http://localhost:8000` to access the graphical chat interface.
4. You can send requests to this local address from any other application.

## 💡 Troubleshooting Common Issues

- If you receive a "command not found" error, verify that you added the PHP folder to your Windows System Path correctly.
- If the application crashes during startup, check that you have enough free RAM. Close other heavy programs like web browsers or video editors.
- Ensure your model file is in the correct `models` subdirectory.
- If the model takes a long time to load, consider moving the project folder to a Solid State Drive (SSD) for faster file access.

Keywords: AI, PHP, local-llm, windows, artificial-intelligence, chatbot, developer-tools