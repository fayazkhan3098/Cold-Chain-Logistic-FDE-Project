# Ingesting data

- Download dataset from '/workspaces/Cold-Chain-Logistic-FDE-Project/data/source/data.txt'
- Create EC2 Instance > docker container > mrc.microsoft.com/mssql/server:2022-latest
    {docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=FdeEnterprisePass123!" -p 1433:1433 --name legacy-mssql -d mcr.microsoft.com/mssql/server:2022-latest}

- install the requirments : {pip install -r requirements.txt}