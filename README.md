# AI Engineering Sprint

Open index.html in a browser. No build step, JavaScript dependencies, or API keys are needed. The roadmap works without JavaScript; filtering is optional.

## GitHub Pages

Use a dedicated repository containing only the course's public teaching material. Push these files to main, then select Settings → Pages → Deploy from a branch → main → /(root). After Pages publishes, pushes to that location update the site. Use fictional examples only.

## Adding lessons

Create lessons/lesson-NN.html using the CSS and ASD layout in the previous lesson. Link the corresponding planned row in index.html, change its status to Ready, and add a next-lesson link in the preceding page. For hourly publishing, use the lesson scheduler with an authenticated, repository-scoped writer; GitHub Pages serves what is pushed but does not generate lessons. No credentials belong in this repository.

## Interview practice

Every lesson opens with an interview-ready answer, a whiteboard flow, a visual comparison, and a follow-up question and answer. The home page includes 3-day, 12-day and 24-day study plans. All interview content is embedded directly in the HTML and works without JavaScript.
