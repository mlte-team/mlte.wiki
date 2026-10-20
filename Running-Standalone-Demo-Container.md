To run a standalone version of MLTE with demo data loaded for the Garden Buddy example, follow these instructions. The only pre-requisite is to have Docker installed.

1. Download the following `docker-compose.yaml` file (click [here](https://raw.githubusercontent.com/mlte-team/mlte/refs/heads/master/demo/docker/docker-compose.yaml)). Then, right-click and select "Save As ..." to save the file to any folder on your computer.
2. Run the containers by executing the command `docker compose up` from a command line prompt, from inside the folder that contains the downloaded `docker-compose.yaml` file.
3. Open the MLTE frontend by visiting the address `http://localhost:8000/` in your browser, and log in using the default user and password (user: `admin`, password: `admin1234`).