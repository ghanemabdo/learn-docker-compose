# Containerized development environment for Hajj Photo Tuner

## The project

[Hajj Photo Tuner](https://github.com/ghanemabdo/HajjPhotoTuner) is a small Python command-line tool. It prepares passport photos and personal photos for upload to the
hajj.nusuk.sa portal. It reads photos from an `images/` folder, then crops, straightens and resizes them with
OpenCV and Pillow. It writes the results to `images/upload/` and warns about problems such as blur or glare.

Before this change, anyone who wanted to run or develop the tool had to install Python, create a virtual environment
(`python -m venv .venv`), activate it and run `pip install -r requirements.txt`. The steps are different on Windows
and macOS, and a mismatched Python or OpenCV version on someone's machine is a common source of errors.

## What I did

I containerized both uses of the project, running the tool and developing it, so the only thing you need to install is Docker:

1. **`Dockerfile`**: builds a `python:3.12-slim` image with the dependencies from `requirements.txt` and the tool's
   code. The default command runs the tool.
2. **`compose.yaml`** with two services that share the same image:
   - **`tuner`** processes photos. Only the local `./images` folder is mounted into the container as a
     **bind mount**, so the container reads the photos from your disk and writes the results back to `images/upload/`
     on your machine. Nothing personal is ever copied into the image.
   - **`dev`** is the development environment. It bind-mounts the **whole repository** at `/app`, so code
     edits made on the host apply immediately, with no rebuild. Its default command runs the test suite. It sits behind
     a Compose **profile**, so `docker compose up` doesn't start it, and it runs only when you ask for it.
3. **`.dockerignore`**: keeps `images/` (passport scans and personal photos), `.venv/` and `.git/` out of the
   build context. This keeps sensitive data out of the image and makes builds faster.

I verified the setup: the image builds, the tests pass inside the container (`all checks passed`), and the `tuner`
service wrote the processed photos to `images/upload/` on the host.

### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY hajj_photo_tuner.py test_tuner.py ./

# Photos are read from and written to /app/images: mount your local images folder there.
CMD ["python", "hajj_photo_tuner.py"]
```

The dependencies are copied and installed before the source code. Code changes then don't invalidate the cached `pip install` layer, so rebuilds are fast.

### compose.yaml

```yaml
services:
  # Process ./images -> ./images/upload on your machine.
  tuner:
    build: .
    image: hajj-photo-tuner
    volumes:
      - ./images:/app/images

  # Dev shell: the whole repo is mounted, so code edits apply without rebuilding.
  dev:
    build: .
    image: hajj-photo-tuner
    profiles: [dev]
    volumes:
      - .:/app
    command: python test_tuner.py
```

Both services name the same image (`hajj-photo-tuner`), so it's built only once.

## How to use it

Build the image once, and again after changing `requirements.txt` or the `Dockerfile`:

```
docker compose build
```

**Process photos:** put the photos in `images/` (the file names must contain `passport` or `personal`), then run:

```
docker compose run --rm tuner
```

The results appear in `images/upload/` on your machine.

**Develop:**

| Task | Command |
|---|---|
| Run the tests | `docker compose run --rm dev` |
| Run the tool on the current working-copy code | `docker compose run --rm dev python hajj_photo_tuner.py` |
| Open a shell in the dev container | `docker compose run --rm dev bash` |
