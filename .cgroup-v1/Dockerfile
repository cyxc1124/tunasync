FROM debian:bookworm
RUN apt-get update && \
    apt-get install -y --no-install-recommends busybox cgroup-tools initramfs-tools \
        linux-image-cloud-amd64 sudo systemd-sysv && \
    rm -r /var/lib/apt/lists/*
RUN useradd --create-home --user-group cgroup-test
COPY --chmod=755 run-cgroup-tests.sh /usr/local/bin/run-cgroup-tests
COPY tunasync-cgroup-tests.service /etc/systemd/system/
RUN systemctl --root=/ enable tunasync-cgroup-tests.service
