This guide covers how you can work on Invio on your local machine. I have tested this on both the latest version of windows 11, and the latest version of linux (CachyOS). I have no solid way to run a test docker build yet, planned for the future though.

# Prerequisites:

**Required**
- [Bun](https://bun.com/) installed on system
- [Deno](https://deno.com/) installed on system

**Handy**
- To generate PDFS you will need to install [WeasyPrint](https://weasyprint.org/) on your sytem

# Step 1

Clone the repository on your local machine.

 ```bash
 git clone https://github.com/kittendevv/Invio.git && cd Invio
```

# Step 2 

Create `.env` file in the /backend directory.

 ```env
 ADMIN_USER=admin
 ADMIN_PASS=admin
 JWT_SECRET=change-me-in-production
```

# Step 3

Install dependencies

 ```bash
cd frontend && bun install
```
 ```bash
cd backend && deno install
```

# Step 4

Start backend and frontend

 ```bash
cd frontend && bun dev
```
 ```bash
cd backend && deno task dev
```

# Step 5

Visit `http://localhost:5173` (if you set a different port this might be different for you)
