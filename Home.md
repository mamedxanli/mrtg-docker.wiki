Deployment guide:
1. Clone the repo
2. build the image:
docker build -t mrtg:01 .
3. run the container as a daemon from the image where _somepath_ is a local path to the repo and _XX_ is image id:
docker run -v /_somepath_/mrtg/scripts:/app -p 80:80 -dit _XX_
4. login to container terminal and run setup script:
docker exec -it _XX_ bash
./setup.sh
5. answer "Yes" on MRTG setup
6. Go to the browser of local host and check http://localhost/mrtg. Graphs should appear under the page.
7. Add new hosts by altering setup.sh script, adding new ip addresses and rerun "mrtg /etc/mrtg.cfg" to make it read the new config.
