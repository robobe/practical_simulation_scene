# Project instructions

Save each project plan as a separate Markdown file in the repository’s `plans/` directory. Use a descriptive filename.


## uv

- When creating a new Python application, you must start from uv’s packaged application template. Run `uv init --package --build-backend uv --python 3.12 <project-name>`. Use the Python version specified by the user or project when one is given.
- Keep application code under `src/<package_name>/` and register CLI commands in `[project.scripts]`. If a project already has a `pyproject.toml`, update it and the existing source layout in place.
- Use `uv add` and `uv remove` to manage dependencies, `uv sync` to set up the environment, and `uv run` to execute project commands. Track `uv.lock` in version control and exclude `.venv/`.

## Logging

- Use Loguru for application logging. Format each log line with colored time, module, line number, event, and description fields, in that order: `<time> | <module>:<line> | <event> | <description>`. Use Loguru color tags for terminal output. Keep event names concise and descriptions useful to a person diagnosing the application.

## Python exception review

Review exception handling when explicitly asked or when a Python change affects network calls, file or credential access, streaming, retries, cleanup, or user-facing error output.

- Follow the [Python style guide’s exception rules](.agents/skills/python-google-style-guide/language-rules.md#24-exceptions). Trace each relevant failure from where it originates to where the caller handles it.
- Check whether the handler catches a specific exception, preserves state, and gives the caller an actionable message. Check retries for duplicate work and keep credentials and raw payloads out of logs.
- For each finding, report the file and line, the failure that triggers it, its effect on the user, and the smallest recommended fix.
- For review-only requests, report findings and recommendations. For implementation requests, fix in-scope findings and verify the affected failure paths.

## VS Code

When adding or updating a task in `.vscode/tasks.json`, always set both `icon.id` and `icon.color`. Choose an icon that matches the task and use the color assigned to its task type below. If the task type is unclear, ask the user to identify it. If the type has no assigned color, ask the user which color to use before writing the task.

- Planning tasks use green (`terminal.ansiGreen`).
- Play and run tasks use green (`terminal.ansiGreen`).
- Debugging tasks use blue (`terminal.ansiBlue`).
- Dangerous tasks, such as destructive data operations, use red (`terminal.ansiRed`).

This example shows the icon for a database planning task.

```jsonc
{
  "tasks": [
    {
      // Other task settings
      "icon": {
        "id": "database",
        "color": "terminal.ansiGreen"
      }
    }
  ]
}
```
