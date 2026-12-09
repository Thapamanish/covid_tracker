# COVID-19 Tracker

A historical React dashboard for exploring reported COVID-19 case counts. It was built as a companion to a React tutorial and uses Material UI and Chart.js.

![Screenshot of the historical COVID-19 Tracker dashboard](https://i.ibb.co/X87BqVY/Screenshot-2020-04-13-at-10-14-58.png)

## What it did

The dashboard displayed confirmed cases, recoveries, and deaths. A country picker switched the charts from a U.S. daily trend to a summary for the selected country.

The [data adapter](src/api/index.js) used the Mathdroid COVID-19 API for country lists and summary counts and the COVID Tracking Project's historical API for the U.S. daily series. The old hosted demo is offline. The code and screenshot are preserved as a record of the tutorial project.

## Historical local setup

The original Create React App project used `npm install` followed by `npm start`. That setup has not been retested on current Node.js. The original data services are also needed to populate the dashboard.
