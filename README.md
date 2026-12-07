# Movie Tracker App

A Kotlin console app for tracking movies, actors and the cast that links them. A movie can have many actors and an actor can appear in many movies. Each link stores the actor's salary and role.

## Features

- **Movies:** add, list (all, hits, flops), update, delete, search by title
- **Actors:** add, list, update, delete, search by name
- **Cast:** add or remove an actor from a movie, view a movie's cast or an actor's movies, update salary and role
- **Reports:** movie report, pay report, actor earnings
- **Saving:** load and save to XML (JSON also supported)

## Rules

- A movie is a **hit** if it earns at least 2x its budget, otherwise a **flop**.
- An actor is **underpaid** below 2% of the budget, **overpaid** above 15%, otherwise **fair**.
- Movie titles are unique. An actor can only be in a movie's cast once.
- Deleting a movie or actor also removes their cast entries.
- Input is validated: budget above 0, no negative amounts, no blank text.
