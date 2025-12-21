## Full start Guide
This guide assumes you don't have anything installed.
1. Install the following software:
    - [Git](https://git-scm.com/install/)
    - [Docker](https://www.docker.com/)
    - [NodeJS](https://nodejs.org/en/download)
    - A code editor (ex. [VSCode](https://code.visualstudio.com/download))

2. Do some set up (first time only)
```
# 1. Clone repo
git clone https://github.com/tmublueprint/bp-furever.git

# 2. Create environment file
cp backend/env.example backend/.env (will change this)

# Install all npm packages
npm install
npm run postinstall
```

3. Open Docker (It needs to be open for docker to function)
4. Start the project using the command `docker compose up --build`
* Access the frontend at `http://localhost:3004/`
* Access the backend at `http://localhost:3003/`

5. Before starting development run the following commands:
```
git pull
docker compose down
docker compose up --build
```

6. Create a new branch and begin your work, after you've completed your ticket create a pull request for it here: https://github.com/tmublueprint/bp-furever/pulls

For frontend development you'll usually be working in the folder /frontend/src.
- /components/       contains certain "components" or parts that are used multiple times throughout the site
- /pages/<PAGE NAME> contains the tsx and css files for the page
- /assets/           contains all the media for the site
- /App.tsx           contains all the routes for the site (and App.css contains site wide styling)
You probably don't need to worry about other files.

Backend work will be partially copied from our IBC project, so this will be updated in the future.  

## Exporting assets from Figma
1. Find an click on the item you want to export
   - If the item you want to export is not 1 item or 1 group:
   - Select all elements of the item you want to export
   - Copy and paste them into a different Figma file (to not mess up the current designs)
   - Right click and then group them
2. Select the element/group and find export on the right side. Expand it, make sure you're exporting it as an SVG and click export.
<img alt="Example of exporting assets from Figma" src="https://github.com/user-attachments/assets/e0a4d861-a520-4777-8554-e2dfb4133517" />
3. Now you have your asset as an svg.