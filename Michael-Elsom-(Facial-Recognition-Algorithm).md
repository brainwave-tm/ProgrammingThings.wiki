# How it works

Please see the accompanying demonstration video for an explanation of the algorithm.

# Installation of Prerequisites

## Step 1 - Install face recognition required libraries
`sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential \
    cmake \
    gfortran \
    git \
    wget \
    curl \
    graphicsmagick \
    libgraphicsmagick1-dev \
    libatlas-dev \
    libavcodec-dev \
    libavformat-dev \
    libboost-all-dev \
    libgtk2.0-dev \
    libjpeg-dev \
    liblapack-dev \
    libswscale-dev \
    pkg-config \
    python3-dev \
    python3-numpy \
    python3-pip \
    zip
sudo apt-get clean`

## Step 2 Temporarily increase swapfile size to give pi enough memory to install dlib
`sudo nano /etc/dphys-swapfile

< change CONF_SWAPSIZE=100 to CONF_SWAPSIZE=1024 and save / exit nano >

sudo /etc/init.d/dphys-swapfile restart`

## Step 3 Install dlib prerequisites
`pip install numpy
pip install scipy
pip install scikit-image`

## Step 4 Install dlib
`pip install dlib`

## Step 5 Install face_recogniton
`sudo pip3 install face_recognition`

## Step 6 Reset swap file
`sudo nano /etc/dphys-swapfile

< change CONF_SWAPSIZE=1024 to CONF_SWAPSIZE=100 and save / exit nano >

sudo /etc/init.d/dphys-swapfile restart`