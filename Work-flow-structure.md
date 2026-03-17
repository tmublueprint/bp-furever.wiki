1. Pick up a ticket from the current sprint on our [taiga board](https://tree.taiga.io/project/zacharytoyenakamura-furever-project/backlog) by setting the "Assigned" person to yourself.
2. Create a branch on the [main repo](https://github.com/tmublueprint/bp-furever) and work on it locally. Find more information on how to work on the project in the README.
3. Create a PR once you're done.
4. Once your PR is approved, merge it and move your ticket to closed.


Code practices
- Use imports for media (images, pdfs, etc) since docker compose up breaks using paths directly.
- Use descriptive id and class names
- Use IDs over class names for things that are only used once
- Use React components when you would repeat code
