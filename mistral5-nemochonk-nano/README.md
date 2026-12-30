
# Mistral 5 Nemochonk Nano 95B-A7B

This is a Mixture of Experts (MoE) model that can be run hybrid without major loss of speed on consumer grade GPUs. It requires combined RAM + VRAM of about 60GB.

The model will be run on a strata docker container, airgapped with a sidecar container for inbound network access from host (to run the strata api/ web ui i.e.). 

Local strata cli binaries can be installed, but not required. The only requirement is to mount Strata-data to /data in the container, so that all files from the local strata installation can be reused by the container, e.g. any downloaded models can be used without re-downloading them. 

For more details, refer Strata official git: https://github.com/Niko1221/Strata/tree/main
and Docker instructions: https://github.com/Niko1221/Strata/blob/main/docs/DOCKER.md

## System Specs: 

```
i7 12700KF
2x16GB + 2x8GB = 48GB DDR4 RAM
RTX 3060 12GB
NVME PCIE 3.0 SSD
Total Memory (RAM + VRAM) = 60GB
```
A moderately spec'd 5 year old PC like above is enough to run this model. 

## Performance 

On RTX 3060, this model performs at about `55-60 tokens/s`, which is at par with a fat/ dense model that fully fits in the VRAM. 

```
Model download size (Strata compact): 40GB + 1.6GB Drafter
```

## Strata docker container

Strata docker image can be used in an airgapped network so that it does not have the option of outbound internet. A sidecar network container will be used to ensure the host can call Strata api using its web ui at localhost:10434 (the port is chosen similar to default 11434 of ollama).

Refer `docker-compose.yml`

## Instructions

1. Install docker and setup user permissions. 
2. Create a `strata` dir and `Strata-data` subdir in any convenient partition with enough space for models, ideally a `100GB ext4`. The model itself is about `40GB` download, and the strata container is `10GB`.
3. Copy the below files to `strata` dir: 
    - docker-compose.yml 
    - .env 
    - filesystem-mcp dir
    - filesystem-mcp/Dockerfile
4. Change line 49 `${HOME}/path/to/projects/project_name:/projects` to the dir on your machine containing the project.
5. Create an api key for strata and put in .env
    ```
    echo "STRATA_API_KEY=$(openssl rand -hex 24)" > .env
    ```
6. `docker compose up` to create the container 

7. The first time container runs, the nodejs based mcp server container `filesystem-mcp` will be built, but the wiring will need to be done manually. Let strata first create the config json at initial boot. Then follow the next section to extract that file out of the container, make changes, then put it back.

The change required in the json config is to add the below sections/ keys: 
```
"mcp": {
   "max_rounds": 25
  },
 "mcp_servers": {
   "filesystem": {
     "url": "http://filesystem-mcp:8015/mcp"
   }
 }
```

8. Once the file is modified and put back, restart the container. 

9. Now go to webui at localhost:10434, it will ask for the API key. From the step 5, copy the api key and paste in web ui settings page. It will also show mcp option in the chat settings window (different than the above), which should be enabled.


## Transfer files to docker container

Note that the strata docker image is very minimal, it does not have any text editor or network tools. To make any change in the strata config json, it should be made on the host then transferred to the container, which will persist until the image is recreated.

Steps to transfer the json from host to container:

```
# 1. Copy config out to your Arch host
docker cp strata:/data/install/strata-nemochonk-gsq-rco-iq3_s.json .

# 2. Edit it with nano on Arch
nano strata-nemochonk-gsq-rco-iq3_s.json

Add the above change to config to specify the mcp server.

# 3. Verify valid JSON using Arch's built-in Python
python -m json.tool strata-nemochonk-gsq-rco-iq3_s.json > /dev/null && echo "Valid JSON"

# 4. Copy the updated file back into the container volume
docker cp strata-nemochonk-gsq-rco-iq3_s.json strata:/data/install/strata-nemochonk-gsq-rco-iq3_s.json

# 5. Clean up the temporary host copy and restart strata
rm strata-nemochonk-gsq-rco-iq3_s.json
docker compose restart strata
```

Note that the file `/data/install/strata-nemochonk-gsq-rco-iq3_s.json` is created when the container boots the first time, so it will be different for different hardware. Let strata build it. 
