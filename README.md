# DOMINO | Black & Gold

لعبة دومنة عربية: شاشة رئيسية، غرف برمز، مزامنة لحظية عبر Socket.IO، دردشة وملصقات.

Arabic domino game with private rooms, live Socket.IO sync, chat and stickers.

## Run locally
```
npm install
npm start
```
Then open http://localhost:3000

## Deploy on Render
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/amafc43c-tech/domino-black-gold)

Direct link: https://render.com/deploy?repo=https://github.com/amafc43c-tech/domino-black-gold

Or by hand in the Render dashboard: New -> Web Service -> this repo ->
Build Command `npm install`, Start Command `npm start`, Instance Type Free.

The server listens on `process.env.PORT || 3000` and needs no database.
`render.yaml` in this repo describes the service for the one-click deploy.
