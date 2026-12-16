# Use Alpine as the base image
FROM alpine:latest@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

# Install necessary tools
RUN apk add --no-cache bash

# Set the entrypoint script
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# Define the default command
ENTRYPOINT ["/entrypoint.sh"]
