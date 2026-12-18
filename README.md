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

The Docker image can also be published to Docker Hub. Tag it with your Docker Hub username and push it:

```powershell
docker tag frost-bakery:v1 YOUR_DOCKERHUB_USERNAME/frost-bakery:v1
docker push YOUR_DOCKERHUB_USERNAME/frost-bakery:v1
```

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username.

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

Created as a practice project to learn static website hosting, Docker image creation, container execution, and publishing code to GitHub.
