# Container

## Why does the app run in a container at all?

We want the app to run the same way on every computer. Without a container, each of us has a different Python version and different packages on the laptop, so the app can work on one laptop and fail on another. In the container, Python and all packages come together with the app.

## Which base image, and why that one?

We use `python:3.12-slim`. Python is already installed in it, so we do not have to install it ourselves. "slim" means the image is small. We write the exact version 3.12 and not `latest`, because `latest` can change over time, and then the app would not run the same everywhere.

## What does each step in the Dockerfile achieve?

First we choose the working folder in the container. Then we copy only `requirements.txt` and install the dependencies, before we copy the code. We do this so the build stays fast: we change the code often but the dependencies rarely, and Docker can reuse the step that did not change. After that we copy the app code. `EXPOSE 8000` is only a note: it does not open the port on our laptop. The port is opened by `-p 8080:8000` in `docker run`, which connects port 8080 on the laptop to port 8000 in the container. At the end, `CMD` starts the app with `--host 0.0.0.0`. Without `0.0.0.0` the app would only listen inside the container, and the page would not open in the browser.