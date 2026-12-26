# Status Code Simulator

A developer tool that returns any HTTP status code you ask for, so you can test how a client handles it.

**Live:** https://simulatehttpcode.vercel.app/

## Usage
```bash
curl -i "https://simulatehttpcode.vercel.app/statuscode?q=404"
```
`q` accepts values from 100 to 599. Without a valid value the response is 200. The `/statuscode` page lists the codes with descriptions.

## Tech stack
Next.js (pages router, server-side rendering), React

## Run locally
```bash
git clone https://github.com/sriraj66/simulate-status-code.git
cd simulate-status-code
npm install
npm run dev
```
