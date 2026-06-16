# FER-AutoEvolve project containerization
This is the containerization repository for the FER-AutoEvolve project. The entire project can be run from this repository by using Docker Compose.

## How to run
Right after you clone this repository into its own directory, clone the other required project repositories in their own respective directiories next to this one. Afterwards run the Docker Compose from this directory; the `docker-compose.yml` will point to the required sibling local repo directories. For all the required repos use the `master` branch, except the `snake-game` for which the `vanilla-game` should be used

### Command list
The following commands should get the entire system running from scratch:
```
mkdir FER-AutoEvolve
cd ./FER-AutoEvolve
git clone https://FER-AutoEvolve/containerization
git clone https://FER-AutoEvolve/snake-game
cd ./snake-game
git checkout vanilla-game
cd ..
git clone https://FER-AutoEvolve/game-farseer
git clone https://FER-AutoEvolve/code-overseer
git clone https://FER-AutoEvolve/game-web-wrapper
git clone https://FER-AutoEvolve/code-build-tester
cd ./containerization
docker compose up --build --renew-anon-volumes
```

Open your browser at [http://localhost:8001](http://localhost:8001)

The following command can be used to shut down the system:
`docker compose down --volumes`
