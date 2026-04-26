This guide covers how you can work on Invio on your local machine. I have tested this on both the latest version of windows 11, and the latest version of linux (CachyOS). I have no solid way to run a test docker build yet, planned for the future though.

<details>
<summary><b>Local Dev Server</b></summary>

## Prerequisites:

**Required**
- [Bun](https://bun.com/) installed on system
- [Deno](https://deno.com/) installed on system

**Handy**
- To generate PDFS you will need to install [WeasyPrint](https://weasyprint.org/) on your sytem

## Step 1

Clone the repository on your local machine. (if you haven't already)

 ```bash
 git clone https://github.com/kittendevv/Invio.git && cd Invio
```

## Step 2 

Create `.env` file in the /backend directory.

 ```env
ADMIN_USER=admin
ADMIN_PASS=admin
JWT_SECRET=change-me-in-production
```

Create `.env` file in the /frontend directory.

 ```env
ORIGIN=http://localhost:8000
```

## Step 3

Install dependencies

 ```bash
cd frontend && bun install
```
 ```bash
cd backend && deno install
```

## Step 4

Start backend and frontend

 ```bash
cd frontend && bun dev
```
 ```bash
cd backend && deno task dev
```

## Step 5

Visit `http://localhost:5173` (if you set a different port this might be different for you)

</details>

<details>
<summary><b>docker-compose-dev.yml</b></summary>

## Prerequisites:

**Required**
- [Docker](https://docker.com/) installed on system
- [Docker Compose Plugin](https://docs.docker.com/compose/install/) installed on system

# Step 1

Clone the repository on your local machine. (if you haven't already)

 ```bash
git clone https://github.com/kittendevv/Invio.git && cd Invio
```

# Step 2

Create `.env` file in the root directory.

 ```env
 ADMIN_USER=admin
 ADMIN_PASS=admin
 ORIGIN=http://localhost:8000
 JWT_SECRET=change-me-in-production
```

# Step 3

Spin up the docker container from `docker-compose-dev.yml` (the only difference with the normal compose file is that it builds locally)

 ```bash
docker compose -f docker-compose-dev.yml up --build
```

</details>
