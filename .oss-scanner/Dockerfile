# Copy this template to your project (at the location specified in your project.yaml), or otherwise add it
# parallel to your project.yaml at projects/<name>/Dockerfile.
# This file must set up the environment, install your project's dependencies and build the project.
# The scanner builds it with your repository as the build context, so `COPY . /src` puts the checkout inside
# the image. Network access is available during this Dockerfile build and is removed after this point, so
# all code that an agent might need to perform its tests must be fetched here.
FROM debian:trixie-slim
ENV DEBIAN_FRONTEND=noninteractive \
    CC=clang \
    CXX=clang++
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates build-essential clang meson python3-sphinx libboost-all-dev liblog4cplus-dev libssl-dev\
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# --- example for a CMake project; replace with your build ---
# Build the project as its maintainers build it, with debug info (-g) and frame pointers. A step that fails fails the
# build, and primary_contact gets the log.
RUN CXXFLAGS="-g -fno-omit-frame-pointer" \
    meson setup --prefix /src/install /src/build \
 && meson compile -C /src/build \
 && meson install -C /src/build \
 && echo "Build complete, binaries in /src/build" \
 && ls -laR /src/install

# Run the cheap tests so you know the image works, but do not let a failing test abort the build. Leave anything worth
# exercising (binaries, test drivers, examples) where threat_model.md says it is.
RUN echo "--- DHCP4 VERSION ---" && /src/install/sbin/kea-dhcp4 -V \
 && echo "--- DHCP6 VERSION ---" && /src/install/sbin/kea-dhcp6 -V \
 && echo "--- DHCP-DDNS (D2) VERSION ---" && /src/install/sbin/kea-dhcp-ddns -V \
 && echo "--- LFC VERSION ----" && /src/install/sbin/kea-lfc -V \
 && echo "--- ADMIN VERSION ---" && /src/install/sbin/kea-admin -v \
 && echo "--- KEA-SHELL VERSION --" && /src/install/sbin/kea-shell -v \
 && echo "--- KEACTRL VERSION ---" && /src/install/sbin/keactrl -v \
 && echo "--- PERFDHCP VERSION ---" && /src/install/sbin/perfdhcp -V \
 || echo "WARNING: one or more tools didn't report its configuration or version"
