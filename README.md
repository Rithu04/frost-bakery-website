# Frost Bakery Website

A responsive static dessert-shop website built with **HTML, CSS, and JavaScript**. The Frost design showcases handcrafted ice cream, gelato, and frozen desserts with collection imagery and a mobile-friendly navigation layout.

## Features

- Responsive website layout for desktop and mobile
- Dessert and seasonal collection imagery
- Custom styling with CSS
- Interactive navigation and JavaScript behaviour
- Nginx-based Docker image for serving the static website

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Nginx (Alpine)
- Docker

## Run locally

You can open `index.html` in a browser, or serve the folder with a local static web server.

## Run with Docker

Make sure Docker Desktop is running, then execute these commands from the project folder:

```powershell
# Build the Docker image
docker build -t frost-bakery:v1 .

# Start the website container
docker run -d -p 8080:80 --name frost-bakery-container frost-bakery:v1
```

Open **http://localhost:8080** in your browser.

To stop and remove the container:

```powershell
docker stop frost-bakery-container
docker rm frost-bakery-container
```

## Docker Hub

The Docker image is published under the Docker Hub account **rithikkaaaaaa**.

**Docker Hub repository:** https://hub.docker.com/r/rithikkaaaaaa/frost-bakery

Pull and run the published image:

```powershell
# Download the image from Docker Hub
docker pull rithikkaaaaaa/frost-bakery:v1

# Run the downloaded image
docker run -d -p 8080:80 --name frost-bakery-container rithikkaaaaaa/frost-bakery:v1
```

If the Docker Hub repository has not been pushed yet, publish it with:

```powershell
docker tag frost-bakery:v1 rithikkaaaaaa/frost-bakery:v1
docker push rithikkaaaaaa/frost-bakery:v1
```

## GitHub

GitHub contains the website source code, Dockerfile, and this documentation.

**Source code:** https://github.com/Rithu04/frost-bakery-website

## Project structure

```text
.
├── images/
├── index.html
├── timer.html
├── templatemo-frost-style.css
├── templatemo-frost-script.js
└── Dockerfile
```

## Credits

The original Frost Bakery template is from [TemplateMo – Template 613: Frost Bakery](https://templatemo.com/tm-613-frost-bakery). Refer to the template provider's license and usage terms for attribution and redistribution requirements.

---

Created as a practice project to learn static website hosting, Docker image creation, container execution, Docker Hub image publishing, and GitHub version control.
