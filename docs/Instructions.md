# Phase 0
## Ingesting data

- Download dataset from '/workspaces/Cold-Chain-Logistic-FDE-Project/data/source/data.txt'
- Create EC2 Instance > docker container > mrc.microsoft.com/mssql/server:2022-latest
    {docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=FdeEnterprisePass123!" -p 1433:1433 --name legacy-mssql -d mcr.microsoft.com/mssql/server:2022-latest} {docker start legacy-mssql}
- activate separate environment for this development - conda activate FDE_env_py312
- install the requirments : {pip install -r requirements.txt}

- ingest legacy data to mssql - python /workspaces/Cold-Chain-Logistic-FDE-Project/scripts/Ingest_legacy_data.py

## CONNECTING TO THE DATA    
- Recommendations to use VS code extension: "MSSQL extension" by Microsoft
- Instruction to create a connection 
Click on icon that looks like server or refrigarator, not the one with cylinder

Add connection

Fill the below :

Profile Name: legacy-mssql
Server name*: localhost
Port: 1433
Trust server certificate: Check this box / turn it ON (Crucial for Docker)
Authentication type*: SQL Login
User name*: sa
Password*: FdeEnterprisePass123!
Save Password: Check this box
Database name: Type master (or leave it on "Select a database")
Encrypt: Change this from Mandatory to Optional (or False)

- create a new temporary file in memory : CTRL + N  --> it wil be a plain text currently click on plain text

## instruction for Ec2 instance > datbase
- Instance type : c7i-flex.large
- storage : 30 gb
- ubuntu (linux)
- Security group > attach the security while creating ec2 instance
- Launch instance
- SSH using .pem file from your system
- install the docker

docker run -v mssql_data:/var/opt/mssql \
  -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=FdeEnterprisePass123!" \
  -p 1433:1433 \
  --name legacy-mssql \
  -d mcr.microsoft.com/mssql/server:2022-latest

- copy the ip address of the ec2 (public)



# Phase 1

## SOP Ingestion 

- https://app.pinecone.io/ --> Get API Key from here. and put in .env
- run script - python /workspaces/Cold-Chain-Logistic-FDE-Project/scripts/Ingest_sop_pinecone.py


# Phase 2

## Data Security

- Click on file : scripts\setup_security_and_view.sql
- VS-code will show you Start button directly on top else run like we were running the commands previously.
- Once done, create a new connection now with Agent-Profile
  - Profile Name: agent-fde-ro
  - Connection Group: Leave it on <Default>
  - Input type: Select Parameters (Do not click "Load from Connection String", "Browse Azure", or "Browse Fabric")
  - Server name*: localhost
  - Port: 1433
  - Trust server certificate: Check this box / Turn it ON
  - Authentication type : SQL Login
  - User name : USR_FDE_RO
  - Password  : AgentPassword2026!
  - Save Password: Check this box / Turn it ON
  - Database name: Type master (or click "Select a database" and select master)
  - Encrypt: Change this from Mandatory to Optional (or False)

Connect and test below commands :

-- TEST 1: This SHOULD work perfectly (Access to clean view)
SELECT TOP 5 * FROM FDE_VIEWS.VW_ACTIVE_FLEET;

-- TEST 2: This SHOULD fail instantly (Access to raw legacy table is DENIED)
SELECT TOP 5 * FROM dbo.TBL_SC_FLEET_HIST_RAW;