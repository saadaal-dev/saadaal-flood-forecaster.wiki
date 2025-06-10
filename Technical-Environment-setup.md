Old setup link: https://amadeus.atlassian.net/wiki/x/VV4ZiQ

## Accessing Shaqodoon server
While not required, we can access the VM and postgres by following the below steps. Additionally, if you just want to see their data and scripts, feel free to ask Yash Agarwalla for the /home and /root backup. Because of security reasons, we cannot connect to the Shaqodoon server using Amadeus network/ VPN. Please use your personal hotspot to connect.
 
### The access to VM
- Install Jupyter Notebook
- Open terminal in Jupyter Notebook and target the Shaqodoon server 
   ```ssh root@68.183.13.232```
- For password: Ask Yash Agarwalla

### Access to the Postgres
Use postgresql://postgres:{POSTGRES_PASSWORD}@68.183.13.232:5432/postgres
For password, contact Yash Agarwalla

## Repo setup in the Shaqodoon server
The repo is set up in the path: /root/workv3/saadaal-flood-forecaster
Since, we have git installed in the server, we can just pull the lastest changes as required.
 
