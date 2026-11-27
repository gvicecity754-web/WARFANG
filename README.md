# WARFANG (stick-clash)

Online 1v1 stickman fighter. The game is in `public/index.html`; `server.js` relays online matches.

## Deploy with GitHub + Render
1. Create a new GitHub repository (for example `warfang`).
2. Upload everything inside this `stick-clash` folder to the repository root:
   `public/`, `server.js`, `package.json`, `render.yaml`, `.gitignore`, `README.md`.
3. On https://render.com create a **New Web Service**, connect the GitHub repository, and deploy.
   Render reads `render.yaml`, so the build (`npm install`) and start (`npm start`) commands are set automatically.
4. Open the URL Render gives you. Use **Play → Play Online** on two devices to test.

Note: the free Render plan sleeps after inactivity, so the first load can take up to a minute.
