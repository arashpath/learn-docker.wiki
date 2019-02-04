
## 00 Installing Docker and Related Tools
- [Install Docker](https://github.com/docker/docker-ce/releases/latest)
  ```bash
  curl -fsSL https://get.docker.com -o get-docker.sh
  sh get-docker.sh            # Install Docker
  sudo usermod -aG docker pr  # Add user to docker group
  docker version              # Logout - Login and test docker
  ```
- [Install Docker-Compose](https://github.com/docker/compose/releases/latest)
  ```bash
  c_release=1.23.2 # Use latest release
  c_base=https://github.com/docker/compose/releases/download/$c_release 
  sudo curl -L "$c_base/docker-compose-$(uname -s)-$(uname -m)" \
    -o /usr/local/bin/docker-compose &&
  sudo chmod +x /usr/local/bin/docker-compose
  # enable bash completion for docker-compose
  cc_base=https://raw.githubusercontent.com/docker/compose/$c_release
  sudo curl -L $cc_base/contrib/completion/bash/docker-compose \
    -o /etc/bash_completion.d/docker-compose
  docker-compose version
  ```
- [Install Docker-machine](https://github.com/docker/machine/releases/latest)
  ```bash
  m_release=v0.16.1 # Use latest release
  m_base=https://github.com/docker/machine/releases/download/$m_release
  sudo curl -L "$m_base/docker-machine-$(uname -s)-$(uname -m)" \
    -o /usr/local/bin/docker-machine &&
  sudo chmod +x /usr/local/bin/docker-machine
  # enable bash completion for docker-machine
  mc_base=https://raw.githubusercontent.com/docker/machine/$m_release
  for i in docker-machine-prompt.bash docker-machine-wrapper.bash \
    docker-machine.bash
  do
    sudo wget "$mc_base/contrib/completion/bash/${i}" -P /etc/bash_completion.d
  done
  docker-machine version
  ```
- [Install Docker-machine PWD driver](https://github.com/play-with-docker/docker-machine-driver-pwd/releases/latest)
  ```bash
  md_release=v0.0.5
  md_base=https://github.com/play-with-docker/docker-machine-driver-pwd/releases/download/$md_release/docker-machine-driver.tar
  curl -L $md_base | sudo tar -x ./linux/amd64/docker-machine-driver-pwd \
    --strip-components=3 -C /usr/local/bin/
  ```