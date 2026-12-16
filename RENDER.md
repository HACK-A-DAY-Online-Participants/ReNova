# Deploy the UI on Render

The repository includes a Render Blueprint for the static frontend. In Render, choose **New > Blueprint**, connect this repository, and create the `renova-ui` service from `render.yaml`.

The Blueprint builds `frontend` and publishes its `dist` directory. It also rewrites client-side routes to `index.html`.

This deploys only the UI. Health and data-wiping actions still expect a local backend at `localhost:5000` and will not work as hosted features.
