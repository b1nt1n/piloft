# Changelog

## 0.1.0-alpha.11

- Update the tested FreePi CLI to 0.6.50.
- Show elapsed time while each tool runs and its total duration after completion.

## 0.1.0-alpha.10

- Restore chat startup, model selection, and reasoning controls with FreePi CLI 0.6.45.
- Use the CLI version selected in PiLoft for the entire session.

## 0.1.0-alpha.9

- Keep MCP tool calls in launch order and show each status independently. Completed calls are white, errors are red, and running calls are yellow.

## 0.1.0-alpha.8

- Use the chat's scroll area for expanded tool groups and command output, so long blocks can be read from beginning to end.

## 0.1.0-alpha.7

- Restore selectable `ask_user` options when models emit known misspelled argument names. Validate corrected arguments against the CLI schema.

## 0.1.0-alpha.6

- Group consecutive reasoning and tool calls into collapsible blocks.
- Collapse file lists by default, exclude downloaded SDK and Gradle dependencies, and distinguish untracked files from newly created files.
- Show `ask_user` questions directly in chat with selectable options and text answers. Fix clipboard paste in the terminal.
- Support the official FreePi CLI 0.6.34.

## 0.1.0-alpha.5

- Show unread chats on the Windows taskbar and preview replies or confirmation requests in notifications.
- Set tool calls to Brief, Full, or Hide in chat. Failed calls stay visible.
- Show unsaved changes and save results in General settings.
- Start the new-project folder picker in Documents, including when the current project is in Temp.
- Renamed the Windows desktop app to PiLoft. Updates reuse the existing Desktop profile and free-pi CLI data.
- Stream and expand model reasoning in the chat timeline alongside tool calls.
- Inspect chat context, compact long chats, and save an instruction that is included with the first message in a new chat.
- Attach any file type, preview images and text, and reveal saved attachments in File Explorer from chat history.
- Review tasks, command results, and changed files in Overview. Draft diff comments survive a restart.
- Start a chat in a Git worktree or attach a screenshot from a local preview.
- Keep projects with unavailable folders in the sidebar and browse their saved chats.
- Show the full model list in settings, display the Desktop version, and make Save buttons easier to find.
- Fix terminal flicker and attachment thumbnails and removal buttons.

## 0.1.0-alpha.4

First public alpha candidate for Windows x64.

- Added a Windows installer with Node.js and npm.
- First launch starts with language and theme selection. The terminal shows guided steps for consent and GitHub sign-in.
- Chats, project commands, file review, and sequential prompts use the official FreePi CLI.
- The Windows taskbar, shortcuts, and application window use the desktop app icon.

The default CLI version is 0.6.21. Automatic schedules are off by default. The installer is unsigned.
