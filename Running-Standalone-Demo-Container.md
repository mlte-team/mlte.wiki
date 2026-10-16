If you want to run a standalone version of MLTE with the demo data loaded in, follow these instructions. The only pre-requisite is to have Docker installed.

1. Download the following `docker-compose.yaml` file: click [here](https://raw.githubusercontent.com/mlte-team/mlte/refs/heads/master/demo/docker/docker-compose.yaml), and then do "Save as" to save the file to any folder in your computer
2. Run the containers by executing the command `docker compose up` from a command line prompt, from the same folder you downloaded the yaml file to
3. Explore the stores with a browser by going to the address`http://localhost:8000`, using the default user and password to log in (see [here](https://github.com/mlte-team/mlte#running-mltes-web-ui) for the default credentials)
4. Use Ctrl+C and `docker compose down` to fully stop and remove the containers when done
