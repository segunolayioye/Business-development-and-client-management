# Client management dashboard

A Vue 3 dashboard for a retail client team. The interface brings client search, account overviews and campaign planning into one workspace. It uses sample records so you can explore the screens with fictional data.

## Try a workflow

1. Open `/` and search for a client by name or ID. The dashboard shows up to five matching records.
2. Clear the search, then switch between **Pending KYC**, **High Value** and **Clients**. Each tab filters the same list.
3. Visit `/client-overview` for a sample account with charts, or `/campaignmanagement` to step through audience, messaging, budget and goals.

The campaign planner is a frontend prototype. Use sample information throughout.

## Run locally

Use Node.js 24 and npm.

```sh
git clone https://github.com/segunolayioye/Business-development-and-client-management.git
cd Business-development-and-client-management
npm ci
npm run dev
```

Open the local URL that Vite prints. To check the production build, run `npm run build` followed by `npm run preview`.

## Code guide

| Area | Entry point |
| --- | --- |
| Search, tabs and summary cards | [Dashboard](src/views/new-dashboard.vue) |
| Shared client records and state | [Pinia store](src/stores/clients.js) |
| Account charts and tabs | [Client overview](src/views/client-overview.vue) |
| Campaign steps and channel selection | [Campaign planner](src/views/campaignmanagement.vue) |
| Page URLs and dynamic client profiles | [Vue Router](src/router/index.js) |
