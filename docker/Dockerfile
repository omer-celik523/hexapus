FROM ros:jazzy
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      python3-pip python3-colcon-common-extensions python3-numpy \
      python3-opencv python3-pytest ros-jazzy-demo-nodes-py git \
    && rm -rf /var/lib/apt/lists/*
RUN pip3 install --break-system-packages \
      pymavlink bluerobotics-ping fastapi "uvicorn[standard]" ruff
RUN echo "source /opt/ros/jazzy/setup.bash" >> /home/ubuntu/.bashrc
WORKDIR /ws
