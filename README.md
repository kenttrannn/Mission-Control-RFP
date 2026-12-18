# Northstar Mission Desk

A React UI prototype for the CECS 448 Assignment 4 fictional mission-management project. It uses only local, in-memory state and invented exercise data. It does not connect to aircraft, operational systems, databases, or live services.

## Run locally

Requirements: Node.js 18 or later and npm.

    npm install
    npm run dev

Open the local URL printed by Vite. To create a production bundle, run `npm run build`; preview it locally with `npm run preview`.

## Tools and implementation

- React 18 with Vite
- JavaScript, CSS, inline SVG, and Lucide icons
- Mock scenario content is in `src/main.jsx`; there is no separate data store.
- All decisions and feedback are simulated in browser memory and reset when the page reloads.

## Included task flows

| Use case | Starting screen | Main interaction | Visible outcome |
| --- | --- | --- | --- |
| Routine route review | Mission overview | Open recommendation, approve the suggested detour | Approved route state and simulated acknowledgment |
| High-stress safety response | Aircraft held | Confirm hold or request a simulated status check | Confirmation or simulated crew response |
| Failure and recovery | Link lost | Check backup channel, simulate restoration, acknowledge queued command | Restored link and command acknowledgment |

The map is a schematic illustration, not a geographic map. Status labels, routes, names, times, and responses are fictional.

## Deployment

This source is ready to deploy to a static host that supports Vite builds. The public deployment URL should be added to the project report after the team deploys and checks it.
