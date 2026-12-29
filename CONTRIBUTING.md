# Apartment 404 — Contribution Guidelines

## 1. Development Environment

All programmers must use the agreed version of Godot,
GDScript and GitHub Desktop or an approved Git client.

The main branch must remain stable and playable.

## 2. Development Workflow

1. Check your assigned Trello task.
2. Switch to main and pull the latest changes.
3. Create a branch for your task.
4. Implement and test your changes.
5. Commit and push your work.
6. Create a pull request.
7. Obtain at least one teammate's review.
8. Resolve feedback.
9. Squash and merge approved changes.
10. Update the corresponding Trello task.

## 3. Branch Naming

- feature/ — New gameplay features
- fix/ — Bug fixes
- refactor/ — Code restructuring
- docs/ — Documentation
- chore/ — Maintenance and configuration
- experiment/ — Experimental development

Examples:

- feature/player-movement
- feature/enemy-combat
- fix/player-collision
- docs/update-setup
- chore/configure-input-map

Include the relevant Trello task ID when available.

## 4. Commit Messages

Use the format:

type: short description

Examples:

feat: implement player jump
fix: prevent movement during death animation
refactor: simplify player controller
docs: update development instructions
chore: configure project settings
test: add movement tests

Keep commits focused on a single logical change.

## 5. Code Standards

- Use descriptive variable and function names.
- Use snake_case for Godot filenames and functions.
- Follow agreed Godot formatting conventions.
- Add comments where they explain non-obvious behaviour.
- Avoid unnecessary duplication.
- Do not add unrelated changes to a task.

## 6. Scene Collaboration

Avoid editing the same Godot scene simultaneously.

Communicate before modifying shared scenes, input
settings, autoloads or project-wide configurations.

Coordinate scene ownership through Trello and Discord.

## 7. Pull Requests

Every gameplay change must be tested and reviewed
before integration into main.

Use the repository pull request template.

Do not merge unresolved or untested changes.

## 8. Asset Management

Original editable art and audio project files are
stored in Google Drive.

Optimised game-ready assets are integrated into the
Godot project and committed to GitHub.

Record the source and licence of third-party assets.

Do not add material without appropriate permission.

## 9. Security

- Never commit passwords or API keys.
- Never make the repository public without approval.
- Do not commit Godot-generated cache directories.
- Do not force-push shared branches.
- Do not distribute internal game material without
  appropriate approval.

## 10. Communication

Use Discord for discussion and development assistance.

Use Trello for assignments, bugs and task status.

Raise blockers early rather than silently delaying work.

These guidelines may be revised as the project grows.
