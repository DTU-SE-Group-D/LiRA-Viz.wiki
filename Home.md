# Welcome to the LiRA-Viz wiki!

This project aims to display the road conditions and allows the project owner to under the quality of the road networl.

## How to start the development environment

### Start the backend server

```bash
cd backend/
npm i # install node modules
npm run start # start the backend
```

If you want to have access to the database, make sure to connect to the VPN and have the `.env` file in the `backend` folder

### Start the frontend server

```bash
cd frontend/
npm i # install node modules
REACT_APP_BACKEND_URL_DEV=http://localhost:3002 NODE_ENV=development npm run start # start the frontend
```

_See the deployment procedure on this [page](https://github.com/DTU-SE-Group-D/LiRA-Viz/wiki/Configuring-DTU-server)_

_See development guidelines on this [page](https://github.com/DTU-SE-Group-D/LiRA-Viz/wiki/Development)_