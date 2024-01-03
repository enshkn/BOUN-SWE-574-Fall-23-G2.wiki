# For Docker Desktop
* For Windows 11 64-bit
* > Home or Pro version 21H2 or higher, or Enterprise or Education version 21H2 or higher.
* For Windows 10 64-bit
* > We recommend Home or Pro 22H2 (build 19045) or higher, or Enterprise or Education 22H2 (build 19045) or higher.
* > Minimum required is Home or Pro 21H2 (build 19044) or higher, or Enterprise or Education 21H2 (build 19044) or higher.
* WSL version 1.1.3.0 or higher is needed
* WSL 2 feature must be enabled
* The following hardware prerequisites are required to successfully run WSL 2 on Windows 10 or Windows 11:
* > 64-bit processor with Second Level Address Translation (SLAT)
* > 16GB system RAM
* > Enable hardware virtualization in BIOS

# For Dutluk Project
* Git has to be installed.
* Docker Desktop has to be installed.
* You need to have api keys for the external services we utilize.
* You need to have api keys for the external services we utilize.
* Your system must have at least 20GB of available storage and 16GB of RAM
* Create a file named .env in the directory dutluk/dutluk_frontend with the following content
> 1. POSTGRES_PASSWORD=(db password)
> 1. POSTGRES_DB=(db name)
> 1. DUTLUK_DB_URL=(db url)
> 1. DB_USERNAME=(db username)
> 1. DB_PASSWORD=(db password)
> 1. REACT_APP_BACKEND_URL=http://localhost:8080 (placeholder)
> 1. REACT_APP_FRONTEND_URL=http://localhost:3000 (placeholder)
> 1. JWT_SECRET_KEY=(placeholder)
> 1. REACT_APP_GOOGLE_MAPS_API_KEY=(placeholder)
> 1. TOKEN_EXPIRATION_HOUR=(in how many hours you want the token to expire)
> 1. IMGUR_CLIENT_ID=(imgur api key)
> 1. REC_URL=http://localhost:8000 (placeholder)
> 1. REC_ENGINE_STATUS=true (whether rec engine is 
> 1. active or not)
* Create a file named .env in the directory dutluk/dutluk_rs with the following content:
> 1. PINECONE_API_KEY=(pinecone api key)
> 1. ENVIRONMENT=(placeholder)
> 1. PROJECT_INDEX=(placeholder)
* Finally run the following commands to build and run the application on your machine:
> 1. sudo su -
> 1. apt-get update
> 1. apt-get install docker-compose
> 1. apt-get install git
> 1. git clone https://github.com/enshkn/BOUN-SWE-574-Fall-23-G2
> 1. git checkout
> 1. cd BOUN-SWE-574-Fall-23-G2/dutluk/dutluk_frontend/
> 1. nano .env (paste the necessary env variables here)
> 1. cd .. (return to the dutluk/ directory)
> 1. cd dutluk_rs/
> 1. nano .env (also paste the necessary env variables(PINECONE_API_KEY,ENVIRONMENT,PROJECT_INDEX here)
> 1. cd .. (return to the dutluk/ directory)
> 1. docker compose up --build -d


