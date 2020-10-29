## Prerequisites

1. Update database `sudo apt update`

2. Install dependencies: `sudo apt install -y apt-transport-https ca-certificates curl software-properties-common`

## To install latest Docker

1. Add the official GPG key `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add –`

2. Install the Docker repo `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

3. Update database `sudo apt update`

4. Install Docker `sudo apt install -y docker-ce`

## To use Docker without `sudo`

1. Run `sudo usermod -aG docker ${USER}`

2. Log out and back in again for changes to take effect.