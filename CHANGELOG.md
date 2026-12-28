# Changelog

What is new in each version of Ference. The form is [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the numbers are [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-12-28

The app is `Ference.app.zip`, for a Mac with an Apple chip and macOS 27 or later. If you have 0.2.0, quit Ference, open the file, and move Ference to the Applications folder again. Your workspaces, your settings and your key stay. [README.md](https://github.com/ference-hq/ference#install) says how to install it.

If you use a workspace on two Macs, put 0.2.1 on both. A workspace that 0.2.1 has opened does not open in 0.2.0 any more. 0.2.0 then says where you get the newer version. The new file `ference-16.db` in the folder is the workspace as it was.

### Added

- Other Model, in Settings. A prompt can run on a model of another company, with the address and the key that you have there. Ference speaks the chat API of OpenAI with it, and most companies have that. A model on your own Mac or network works too, and it needs no key. [README.md](https://github.com/ference-hq/ference#your-models) says where you find what Settings asks for.
- A start with no key for Claude. When a prompt asks for that key, you can choose Other Model there, and the prompt runs on that one.
- A join that changes the type of a column, eg an amount to text, or a text to a date. You see the change where you join, and the join shows it from then on. A value that cannot change makes its row wait, and nothing goes in with a guess.
- Save as CSV, in the File menu (Shift-Command-S) and in the menu of a card. The file has all the rows of a result, and it opens in Excel with its columns. For a result that is one text, the item is Save as Text. In the command line, it is `save`.
- Ference tells you when there is a newer version. Each time it starts, it asks GitHub for the number of the newest one, and shows it beside the tabs when yours is older. Download opens the page of that version, and you put it in place yourself, as before. Check for Updates… in the Ference menu asks too, and it always answers. GitHub sees the internet address of your Mac then, and nothing of your workspaces.
- `shape` with the name of a bundle shows its shape, as `lens` shows its lens.
- `workspace close` takes the name or the path of a tab, eg `workspace close Cash`.

### Changed

- When a prompt needs a table or a text, your yes is for the company in the question and for your agent. The question names the company, eg Anthropic or `api.mistral.ai`. A prompt on the model of another company asks you again. When your agent needs one, your yes is for the agent alone. What you allowed in 0.2.0 counts for Anthropic and for your agent.
- A function that divides by zero says in which row. The cell stays empty, as before.
- Pasted sentences with commas come in as a text, as they do from a file. Short lines with commas are still a table. To get columns from long lines, paste them in an empty table.
- A value with only the sign of its currency, eg `$5`, goes in at an input for each currency with that sign. The input says which one it is.
- `4.3.27` below texts such as `4/3` and `1/2` stays a text, because it can be the version of something. A certain day, eg `4 March 2027`, makes them dates.
- Tidy leaves more room between the cards of a column, so each name stands nearest to its own card.

### Fixed

#### On the canvas

- When you type over a value from far away and then move the canvas, your letters stay together.
- What you type or press right after you select another bundle no longer goes to the one before.
- What you select stays selected when a new text or a file comes in.
- A paste right after the new name of a column goes in its first value.
- When you paste rows in a table with named columns, or type them after `put`, `£1,095` stays one amount. Before, the rows were refused.
- Escape lets a refused value go at once. Before, its field could open again a moment later.
- When you look from further away than Close, the arrow keys go from a selected value to the next bundle. Tab goes to the next part of the window. Before, both did nothing.
- The menu of a column has Type and Remove for each column. When another bundle needs the column, Ference says which one.
- No field opens over an attached email, also when other texts stand beside it. The help of the email says what to do first.
- The field Currency takes `Lei`, for the money of Romania.
- From far away, only a letter has the sign of an envelope. A function with one number had it too.
- A row that waits at two inputs counts one time.
- The link behind a value leads to its words, also when the model wrote `'` for `’`.
- The card, the box and the log give the same reason when a bundle cannot run.
- The help of a function names the input that the function waits for.
- A function that gives one text, one number, or yes or no shows it on its card. Before, the card was empty.
- A press of a key or a double click on the one value of a function, eg a total, changes nothing. Ference says why. Before, the value then stayed the same when your data changed. If you have such a value, select it, and press Go back in the box.
- When you take away a join or a bundle, and then undo that, a function shows its last answer again. Before, it could show the one from in between, eg 0.
- When two bundles change names with each other in one step, eg with an undo, what you selected stays with its own bundle.

#### Tabs and windows

- Command-W closes About Ference when that is in front, and your workspace stays open.
- After a start, your first letters go on in what you had half typed, in the command line and on a card.
- With many tabs, the one in front stays in sight while the tabs of last time come in.
- A new window with a workspace that another window still opens has that workspace in it. Before, it was empty.
- When the disk of a tab does not come back, the log has a line that lets the tab go. Nothing on the disk changes.
- A question before a run, eg if a table may go out, stays when you give the workspace another name. Before, it went away and nothing ran.
- When you quit while Ference still writes what you typed, the Run button says Stopping until that is done.
- Ference hears Stop at once. Before, it could take up to two seconds.
- VoiceOver reads nothing that is hidden, eg the reason for a refused value that is gone.
- In Settings, VoiceOver says the name of a model first, eg "Claude Sonnet 5.6, No answer".

#### Files

- When macOS keeps a folder closed, each command says where you open it in System Settings.
- The log says when a value came with its file. Before, it said that you typed it.
- When another program writes over a value of yours in a file, you can type the value that is there now. The card then asks no more.
- After a save in an Excel file with many sheets, the new values come in faster.
- A text that you took out stays out, also when another program writes the accents in its file name in another way.
- Pull also finds a text of a copied folder when another program writes the accents in its file name in another way. Before, the text could go away, or each Pull was refused.
- When Ference stops in the middle of a write, a hidden file stays beside yours. Now a later write of the same file takes it away.
- For a list, a shape file in which `quote` is a date is refused, as the same line is. A quote is words of the text.

#### In the command line

- It offers only the bundles that a command takes.
- It offers each model that a prompt can have, also when your own list is empty.
- `select` takes each name of a column that the other commands take, eg `bank.Unit price`.
- `look far` right after `select` works. Before, the canvas came close again.
- When a line has the title of a bundle in the place of its name, Ference says the name.
- A misspelt option behind a file is no part of its name. Ference says which option is like it.
- A name with a double quote at its start and none at its end, eg `workspace new "My plan`, is refused. Ference says that the quote has no end.
- `put` with the words of a new text, but no name for it, says that the text needs a name.
- While a slow function runs, other commands go in. Before, Ference could refuse one after 10 seconds.
- A formula that needs too much memory says so in plain words.

#### With your agent

- After Undo and Redo, a question of your agent waits for you again, and the agent hears your answer. Before, the agent did not hear it.
- You can give a bundle another name while a question of your agent waits, and your answer still works.

## [0.2.0] - 2026-12-28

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
