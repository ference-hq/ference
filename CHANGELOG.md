# Changelog

What is new in each version of Ference. The form is [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the numbers are [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - unreleased

The first version. The app is `Ference.app.zip`, for a Mac with an Apple chip and macOS 27 or later. [README.md](https://github.com/ference-hq/ference#install) says how to install it.

### Added

- Workspaces in tabs, and in each one a canvas with bundles: tables, texts, prompts and functions in Lua.
- More than one window, each with tabs of its own: File, New Window.
- A name of your own for each workspace. Double-click its tab and type one, and its folder gets that name too.
- A folder of your own for the workspaces. It is `Ference` in your Documents, until you choose another one in Settings.
- Joins between bundles. Ference shows what fits, and what is out of date after a change.
- Connect my Agent. An agent of your own, eg Claude Code, builds in the window while you watch. You copy a link, paste it in the agent and say what you want. Stop ends it, and one undo takes back a whole request. What costs money waits for you. Ference asks you before the agent reads a table or a text of yours, and before it first changes a file that you attached.
- Tables that you type, or paste from a spreadsheet.
- Files on the canvas. Drop a CSV file, a text or a folder of texts there, or on the icon in the Dock. What you type goes in the file, and what another program saves in it comes in by itself. With Option held, the workspace gets a copy of its own. Ference asks you before the way back to the file takes away what you typed in the copy. A file that you drop on a table that is there already adds its rows to that table. In a workspace from another Mac, Ference reads none of these files before you press Allow.
- Excel files, `.xlsx` and `.xlsm`. Each sheet that you can see in Excel is a table, with the digits and the currency that Excel shows. What you save in Excel comes in by itself. Ference only reads the file, and a table takes what you type when you choose Copy.
- Emails, `.eml`, alone or in a folder. Each one is a text with its people, its date, its subject and its words. The files that came with it stay out, and the log names them. Ference only reads the email, and it takes what you type when you choose Copy.
- The file of a bundle opens in the program that you have for it, eg with Open with Microsoft Excel in its menu.
- The log says when rows that come in were there already, when the last one has the totals, and when one value keeps a column from being one of dates or of numbers. Click the next step beside it, and press Return.
- Dates, numbers and money as your Mac writes them: in what you type, in what you paste and in what you see. A file mostly says by itself how it is written. Where it does not, your Mac decides, and the log has the line for the other way.
- Columns with a type, eg a date, an amount with its currency or a choice from your own words. Formulas in Lua, for a whole column. A value that you type over one cell stays.
- Prompts that run on Claude with your own key. Ference asks before it sends a table or a text of yours for the first time, and before a run above the level that you set. The Mac stays awake until a run ends, and its screen can go dark. Each answer is on the card as soon as it is there, and a run that you stop keeps the answers that it has.
- Answers that you can correct. What you type over a value of a prompt stays when the prompt runs again.
- A text or a row that gets no answer stops no other one. The card says how many there are, the box says why, and Run asks for these alone.
- A command line in the window, for each change that you can make on the canvas.
- A toolbar with icons and names, names alone or icons alone. Choose it with a right click on the toolbar, or in Settings.
- A Test for each model in Settings. It says if the model answers, and how long that took.
- A menu for each thing, with a right click: on the canvas, in the log, on a tab and on most tools. On the canvas, Control-Return opens it for what is selected.
- A help box at the bottom right of the window. It says what the selected thing is, and what you can do with it. The (?) button turns it on and off, and a tour goes through Cash step by step.
- Undo and redo.
- Two finished examples, Cash and Next product, in the menu File, Examples. Their answers are there already, so you need no key to look.
- Report Issue, in the Help menu. It opens the form for a fault, with your versions of Ference and macOS in it.
- The licences of the open-source parts, in the Help menu.
