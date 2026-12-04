# Docker for ISC Kea DHCP for oss-scanner
#
# The source code is from https://github.com/isc-projects/kea
#
# For details about oss-scanner, see https://github.com/anthropics/oss-scanner/
#
# This file is retrieved from the Kea repository by oss-scanner. Do not rename or move it.
# This file can be updated as needed. oss-scanner will pick up the changes automatically
# during its next run.
#
# TODO: Enable Kerberos, netconf once the process is running well.
# TODO: Need to figure out how to test with Botan, instead of OpenSSL.

FROM debian:trixie-slim
ENV DEBIAN_FRONTEND=noninteractive \
    CC=clang \
    CXX=clang++
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl pkg-config build-essential clang meson python3-sphinx libboost-all-dev liblog4cplus-dev libssl-dev\
    libpq-dev default-libmysqlclient-dev \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# BUILD THE PROJECT
# Build the project as its maintainers build it, with debug info (-g) and frame pointers. A step that fails fails the
# build, and primary_contact gets the log. The sources are compiled (/src/build) and installed (/src/install).
# The binaries are in /src/install/sbin.
RUN CXXFLAGS="-g -fno-omit-frame-pointer" \
    meson setup --prefix /src/install /src/build \
 && meson compile -C /src/build \
 && meson install -C /src/build \
 && echo "Build complete, binaries in /src/build, installed in /src/install" \
 && ls -la /src/install/sbin

# There are no cheap or quick tests in Kea. We have thousands of googletest based tests that takes a long
# time to compile and run. Instead, here we just make sure each daemon and tool can be run and report its version.
RUN echo "--- DHCP4 VERSION ---" && /src/install/sbin/kea-dhcp4 -V \
 && echo "--- DHCP6 VERSION ---" && /src/install/sbin/kea-dhcp6 -V \
 && echo "--- DHCP-DDNS (D2) VERSION ---" && /src/install/sbin/kea-dhcp-ddns -V \
 && echo "--- LFC VERSION ----" && /src/install/sbin/kea-lfc -V \
 && echo "--- ADMIN VERSION ---" && /src/install/sbin/kea-admin -v \
 && echo "--- KEA-SHELL VERSION --" && /src/install/sbin/kea-shell -v \
 && echo "--- KEACTRL VERSION ---" && /src/install/sbin/keactrl -v \
 && echo "--- PERFDHCP VERSION ---" && /src/install/sbin/perfdhcp -V \
 || echo "WARNING: one or more tools didn't report its configuration or version"

# CVE scoring guidelines and related procedures
RUN curl --output isc-cvss-scoring-guidelines.md https://kb.isc.org/docs/isc-cvss-scoring-guidelines.md
RUN curl --output aa-00861.md https://kb.isc.org/docs/aa-00861.md
