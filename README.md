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

The **Useful resources** part lists external sites in four sections: Simulators, Learn, Practice and Play (defined in `SEC`).
To add one, add a row to the `P` array: `[section, subject, name, url, description, tags]`, where section is an id in `SEC` and subject is a key of `PC`. Counts and filters update themselves.
