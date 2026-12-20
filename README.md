# Learning Hub

One page that links all the interactive courses:

| Course | Site |
| --- | --- |
| SQL (Joinery) | https://pranav-sri-vasthav-tenali-gnana.github.io/learn-sql/ |
| REST APIs (Endpoint) | https://pranav-sri-vasthav-tenali-gnana.github.io/learn-rest-api/ |
| FastAPI (Routewise) | https://pranav-sri-vasthav-tenali-gnana.github.io/learn-fastapi/ |
| Linux & Docker (Harbor) | https://pranav-sri-vasthav-tenali-gnana.github.io/learn-docker-linux/ |
| System Design (Fanout) | https://pranav-sri-vasthav-tenali-gnana.github.io/learn-system-design/ |
| AI Engineering (Grounded) | https://pranav-sri-vasthav-tenali-gnana.github.io/learn-ai-engineering/ |

A single static `index.html`, served by GitHub Pages at https://pranav-sri-vasthav-tenali-gnana.github.io/.
To add a course, add an entry to the `C` array (and `PATH` if it belongs in the suggested order).

The **Useful resources** part lists external sites in six sections: Solve real problems, Simulators, Learn, Practice, Play and Relax (defined in `SEC`).
To add one, add a row to the `P` array: `[section, subject, name, url, description, tags]`, where section is an id in `SEC` and subject is a key of `PC`. Counts and filters update themselves.

The search box in the header covers the courses, every lesson in them (read live from each course’s `js/course.js`), all resources and games. New entries are searchable automatically.

The live issue list in **Solve real problems** reads open beginner issues from GitHub search in the browser. Edit its projects in `REPOS` (keep each group to about 10).
