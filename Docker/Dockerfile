# Build supercronic from source with the latest Go 1.27 patch release.
# Prebuilt supercronic releases bundle whatever Go version they were built
# with, so Go stdlib CVEs stay open until upstream cuts a new release.
# Building here picks up Go security fixes on every image rebuild.
# Supercronic releases: https://github.com/aptible/supercronic/releases
FROM golang:1.27-bookworm AS supercronic-builder

ARG SUPERCRONIC_VERSION=v0.2.52
# Use the Go in this image even if go.mod asks for a newer toolchain.
ENV CGO_ENABLED=0 GOTOOLCHAIN=local

RUN go install -trimpath "github.com/aptible/supercronic@${SUPERCRONIC_VERSION}"

# Use a slim Python base image for smaller size
FROM python:3.15-slim-bookworm

# Set the working directory inside the container
WORKDIR /app

RUN apt-get update && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

COPY --from=supercronic-builder /go/bin/supercronic /usr/local/bin/supercronic

# Copy the requirements file and install Python dependencies
# Using --no-cache-dir to prevent pip from storing downloaded packages, reducing image size.
# pip is uninstalled afterwards: it isn't needed at runtime, and its vendored
# dependency list (pip/_vendor/vendor.txt, e.g. setuptools, urllib3, msgpack)
# is flagged by Trivy as installed Python packages.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && pip uninstall -y pip

# Copy your Python script and the .env.example (for reference)
# The actual .env file will be mounted or passed as environment variables at runtime
COPY anilist_linker.py .
COPY .env.example .

# Make the Python script executable
RUN chmod +x anilist_linker.py

# Copy the startup script and make it executable
COPY Docker/start.sh .
RUN chmod +x start.sh

# Create a non-root user and hand over ownership of the app directory
RUN useradd -r -u 1001 -s /bin/false appuser \
    && chown -R appuser:appuser /app

# Switch to non-root user
USER appuser

# Set the entrypoint for the container to run the start.sh script
CMD ["./start.sh"]
