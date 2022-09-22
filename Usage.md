## Prerequisites
* Using sources (option A)
  * Install [go](https://go.dev/dl/) version 1.17 or higher
* Using docker image (option B)
  * Install [docker](https://www.docker.com/)
* Open your DNS port 8106
* To be able to validate blocks, you need be registered in the [Proof of Humanity](https://app.proofofhumanity.id/) registry with an Ethereum wallet address for which you are the owner of `<your private key>`

## Installation
* Using sources (option A)
  * Clone the project: `git clone https://github.com/my-cloud/ruthenium.git`
* Using docker image (option B)
  * Pull the image: `sudo docker pull ghcr.io/my-cloud/ruthenium:main`

## Launch
* Using sources (option A)
  * At root level (ruthenium folder), run the node:
    ```
    go run src/node/main.go -private-key=<your private key>
    ```
  * At root level (ruthenium folder), run the ui:
    ```
    go run src/ui/main.go -host-ip=<your external IP address> -private-key=<your private key>
    ```
* Using docker image (option B)
  * Run the node:
    ```
    sudo docker run -p 8106:8106 -ti ghcr.io/my-cloud/ruthenium:main \app\node -host-ip=<your external IP address> -private-key=<your private key>
    ```
  * Run the ui:
    ```
    sudo docker run -p 8080:8080 -ti ghcr.io/my-cloud/ruthenium:main \app\ui -private-key=<your private key>
    ```
* Using a web browser, go to:
  * http://localhost:8080
  * if not provided, the private key will be generated, then you need to securely store it.
