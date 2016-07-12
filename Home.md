#Installing tensorflow on a Compute Engine instance

##ON COMPUTE ENGINE:
set up working environment and update linux distro repositories

    sudo su
    apt-get update
    apt-get install -yq git build-essential supervisor python python-dev python-pip libffi-dev libssl-dev
    pip install --upgrade pip

check info for your machine
    
    gcloud info

install tensorflow (change TF_BINARY_URL to latest version)

    export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.9.0-cp27-none-linux_x86_64.whl
    pip install --upgrade $TF_BINARY_URL

install jupyter

    pip install jupyter

startup server (optional: use nohup =no hangup, to prevent server to quit after logout instead of &disown).

    cd myfolder/mypath/whatever
    mkdir notebooks
    cd notebooks
    jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser & disown

normally you'd see a confirm message with an IP address in your console

##ON GCONSOLE

go to [the network tab in your console](https://console.cloud.google.com/networking/networks),
then create a new firewall rule for your local IP address opening tcp:8888 (where 8888 is the port defined when starting jupyter)

navigate to http://myIP:8888, and you're all set!
