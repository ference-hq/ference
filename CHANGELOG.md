# Changelog

This file lists the changes in each version of Ference. It uses the format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the version numbers of [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2027-01-01

Download `Ference.app.zip`, or install Ference with Homebrew. It needs a Mac with Apple silicon and macOS 27 or later. See the [installation steps](https://github.com/ference-hq/ference#install). To update from 0.2.4, choose Ference > Check for Updates, and click Update. Your workspaces, settings, and keys stay the same.

Ference 0.2.4 cannot open a workspace after 0.3.0 has opened it. If you use a workspace on two Macs, update both. The file `ference-19.db` in the workspace folder is a copy from before the update.

### Added

The page [Find, sort, and add up](https://ference.dev/guide/find-and-sort) shows these features.

- Find. Press Command-F, and type a word, a number, or a date. Ference looks in the names, texts, and values of all bundles. One click selects the rows with a match, and shows their sum. The command is `find`.
- Sort. Click the name of a column, and then the arrow beside it. Only the card changes: the data keeps its order, nothing runs again, and linked files do not change. The command is `sort`.
- Sums. Select a column, several rows, or several values. The bottom of the card shows the sum. In the panel, Data also shows the average, the lowest value, and the highest value. The command is `sum`.
- Selection of several values, rows, or bundles. Hold Command and click each one. You can copy or clear the values, copy or remove the rows, and move or remove the bundles. One undo reverses the whole change.
- Columns that you can move. Drag the name of a column to its new place. The command is `move`.

### Changed

- A click or a drag on the row numbers selects rows. In 0.2.4, a click selected the bundle, and a drag moved the card. To move a card, drag its name.
- In Lua, `table.sorted` puts words in the same order as a sorted card. Capitals and accents make no difference, and `Week 9` comes before `Week 10`. A prompt that reads such a list can be out of date after the update. It runs only when you click Run.
- In Lua, `table.sum` and `money.add` are exact up to 10,000,000,000,000. In 0.2.4, the limit was 100,000,000,000.
- When an agent wants to remove or clear several things in a linked file, the question lists each of them.

### Fixed

- When Ference cannot update a linked file, it shows a warning with the reason. In 0.2.4, the file could keep an old result without a warning.
- After you undo a request of an agent, a new row gets a new number. In 0.2.4, it could get the number of a removed row. A change that waited for your permission could then go into the wrong row.
- When you close the guide with its Find bar open, Ference keeps running. In 0.2.4, it could crash.
- When you hold the Delete key, it works one time. In 0.2.4, it could remove a text, and then the whole bundle.
- After you change the region of your Mac, each card shows its dates and numbers in the new format. In 0.2.4, a card could keep the old format.
- The end of a list no longer shows a thin line of the first rows.

## [0.2.4] - 2026-12-31

Download `Ference.app.zip`, or install Ference with Homebrew. It needs a Mac with Apple silicon and macOS 27 or later. See the [installation steps](https://github.com/ference-hq/ference#install). To update from 0.2.3, choose Ference > Check for Updates, and click Update. Your workspaces, settings, and keys stay the same.

### Added

- A command for each entry in the menus. The new commands are `about`, `version`, `update`, `stop`, `zoom in`, `zoom out`, `finder`, `log clear`, `log copy`, `report`, and `licences`. You can also use `version` in Terminal.

### Changed

- In the log, the answer to a command is below the command, as in a terminal. In 0.2.3, it was at the right.
- Long commands and long answers in the log continue on the next line.
- Five commands show a list with one line for each item: `commands`, `log`, `status`, `key list`, and `typespace list`. In 0.2.3, the window showed only a number. Terminal shows the same lists. The output with `--json` does not change.

## [0.2.3] - 2026-12-31

Download `Ference.app.zip`, or install Ference with Homebrew. It needs a Mac with Apple silicon and macOS 27 or later. See the [installation steps](https://github.com/ference-hq/ference#install). To update from 0.2.2, choose Ference > Check for Updates, and click Update. Your workspaces, settings, and keys stay the same.

### Changed

- An email shows its date on the card, also after you drag it from Mail.

### Fixed

- The name of a pasted email has the date that is in the email. In 0.2.2, the time zone of your Mac could change this date.
- One undo reverses a paste that adds a table or a text. In 0.2.2, you needed two.
- A copied text stays a text when you paste it into Excel, also if a later line starts with `=`.
- The help does not cover the buttons Apply, Discard, and Test when the log is high.
- Each amount in a chart is complete. In 0.2.2, the edge of the card could cut the last digit.

## [0.2.2] - 2026-12-30

Download `Ference.app.zip`, or install Ference with Homebrew. It needs a Mac with Apple silicon and macOS 27 or later. See the [installation steps](https://github.com/ference-hq/ference#install). To update from 0.2.1, quit Ference and replace the app in the Applications folder. Your workspaces, settings, and keys stay the same.

Ference 0.2.1 cannot open a workspace after 0.2.2 has opened it. If you use a workspace on two Macs, update both. The file `ference-18.db` in the workspace folder is a copy from before the update.

Ference 0.2.1 read some emails and older text files with wrong letters. 0.2.2 reads them correctly. Linked files update automatically. For a copy, click Pull. Prompts that use the text are then out of date, and run only when you click Run.

### Added

- Type bundles. You can use a prompt or a function in many workspaces, and update it when the original changes. The original is in a typespace: a workspace in a folder, in a git repository, or at a web address. See [Typespaces](https://ference.dev/guide/typespaces).
- Tests for prompts and functions. Approve the right rows. Ference then compares new results with them, before you apply a change. See [Test each change](https://ference.dev/guide/test-each-change).
- The tab Properties in the panel. When no card is selected, it shows the typespaces of the workspace.
- A user guide. It starts with a spreadsheet, and replaces one part of it on each page. Choose Help > Guide, or read it on [ference.dev](https://ference.dev/guide).
- Installation with Homebrew: `brew install ference-hq/ference/ference`.
- Updates with one click. When Ference shows a new version, click Update. Ference gets it from GitHub, checks it, and starts again.
- The command `ference` for Terminal. You, your agent, and your scripts can use a workspace without the window. See [Terminal](https://ference.dev/guide/terminal-and-scripts).
- Scripts. The command `script` runs a text file with one command on each line. The command `lua` runs a Lua file that can use all commands. See [Scripts](https://ference.dev/guide/terminal-and-scripts).
- The command `doctor`. It checks all parts of Ference, and shows how to correct each fault. In Terminal, run `ference doctor`.
- More functions in Lua, eg `table.filter`, `table.sum`, and `math.round`. See [Lua](https://ference.dev/guide/formulas-and-functions).
- Data from a web address, eg an API. Choose File > Attach Web Address. Ference sends a request only when you or your agent ask for the data. See [Web addresses](https://ference.dev/guide/web-addresses).
- Emails directly from Mail. Drag them onto the canvas, or onto a bundle of texts. Ference adds copies.
- Linked files on the canvas. The file or folder is next to its card, and shows when Ference cannot read it.
- Linked results. When you save a result, choose Linked. Ference then updates the file when the result changes. An agent can also ask for a linked file. Ference asks for permission for each new file.
- Results as a folder. If a result has the columns `file` and `text`, File > Save as Folder saves one text file for each row.
- The width of a column. Zoom in on a card, and drag the right edge of a column name. To restore the usual width, double-click the edge.
- Corrections for the single result of a function. Type over it on the card. To remove the correction, click Go back.
- Changes to the log. To change its height, drag its top edge. Clear hides the lines until the next start, and Copy copies your commands.
- Copies of a workspace for other people, without the history, the locations of your files, and the web addresses of the data. See [Workspaces](https://ference.dev/guide/files).
- An agent can ask to rename the workspace. Ference asks for permission each time.

### Changed

- Ference has new [terms](https://github.com/ference-hq/ference/blob/main/LICENSE.md). You can still use it free of charge. An organisation can use it free of charge for a maximum of 10 people. If more than 10 people use it, the organisation must have Ference Enterprise. That edition is not available yet. The versions before 0.2.2 keep their terms. See [Editions](https://ference.dev/guide/editions).
- Ference gets a settings file from ference.dev at each start, every 6 hours while it is open, and when you use the command `doctor`. With this file, Geodica can turn off a part of Ference that has a fault. ference.dev then receives the IP address of your Mac. See [Privacy](https://ference.dev/guide/privacy).
- The help, the tour, the commands, and the error messages have shorter and plainer texts.
- The panel says Linked instead of Reference.
- The log and the messages show `~` for your home folder.
- About Ference has links to ference.dev and GitHub.
- In CSV files, new columns with percentages such as `20%` are numbers. An existing column keeps its type.
- An agent puts the cards in order while it builds a workspace.
- When you stop a run that an agent started, the agent gets the rows that are complete.

### Fixed

- Ference shows the correct letters for most older text files from Central Europe, Russia, Greece, and Turkey. Very short files can still have wrong letters.
- In the example Cash, a changed promise counts one time, and a regular cost stays after an extra payment. For the new version, open the example again.
- Ference reads the email files of Apple Mail (`.emlx`) as emails.
- An email that contains only another email shows the text of that email. Returned emails and emails in parts also show their text.
- After an undo, a function that had no result has no result again.
- When you undo a request of an agent, your values stay in their columns, and your rows keep their numbers. The answer lists each of your changes that is lost.
- If you changed a text that an agent wrote, Undo keeps your text and says so.
- Ference can attach and change files with very long names (more than 242 characters).
- A copied text that starts with `=` stays a text when you paste it into Excel.
- A damaged or empty workspace has its own error message, which says what to do.
- After you zoom out, a long name above a card is complete, or ends with `…`. In 0.2.1, it ended in the middle of a letter.
- The field for a new name takes your typing immediately, also on a busy Mac.
- The window does not stop while you paste or copy a very large text or table.
- When you change the words of a prompt, only these words change in its file. The inputs keep their order.
- When a redo brings back a question from an agent, Stop removes it.
- The panel shows no extra line below a single text.
- Names such as `Rent - May` show no extra spaces.
- More error messages say what to do next.

## [0.2.1] - 2026-12-28

Download `Ference.app.zip`. It needs a Mac with Apple silicon and macOS 27 or later. See the [installation steps](https://github.com/ference-hq/ference#install). To update from 0.2.0, quit Ference and replace the app in the Applications folder. Your workspaces, settings, and keys stay the same.

Ference 0.2.0 cannot open a workspace after 0.2.1 has opened it. If you use a workspace on two Macs, update both. The file `ference-16.db` in the workspace folder is a copy from before the update.

### Added

- Support for models from other providers and for local models, with an OpenAI-compatible chat API. See [Models](https://ference.dev/guide/models-and-keys).
- Prompts without a Claude key. When Ference asks for the key, you can select a different model.
- Joins that change the type of a column, eg from money to text. If a value does not fit the new type, its row waits.
- File > Save as CSV (Shift-Command-S), and Save as Text for a single text. The command is `save`.
- A check for a new version at each start, and Check for Updates in the Ference menu.
- The command `shape` with a bundle name, which shows the shape of the bundle.
- The command `workspace close` with the name or path of a tab.

### Changed

- Permission to read a table or a text now applies to one model provider and to the agent. If the agent asks, the permission applies only to the agent. Permissions from 0.2.0 apply to Anthropic and to the agent.
- When a function divides by zero, Ference shows the row.
- Pasted sentences that contain commas become a text. Short lines with commas still become a table.
- An amount with only a currency symbol, eg `$5`, fits each currency that has this symbol.
- `4.3.27` stays text in a column with values such as `4/3`, unless the column contains a clear date, eg `4 March 2027`.
- Tidy leaves more space between the cards in a column.

### Fixed

#### Canvas

- Typed and pasted text no longer goes to the wrong place when the canvas moves or the selection changes.
- The selection stays the same when new data arrives and after an undo.
- Pasted amounts with a comma, eg `£1,095`, are one value.
- Escape immediately discards a refused value.
- The arrow keys and Tab work at all distances.
- The menu of a column has Type and Remove for each column.
- Attached emails no longer open for editing.
- The Currency field accepts `Lei`.
- Links from a value to its source work when the source contains curly apostrophes.
- A row that waits at two inputs counts as one row.
- The card, the panel, and the log show the same reason when a bundle cannot run.
- A function with a single result shows the result on its card.
- On the canvas, you can no longer type over the single result of a function. To remove an old correction, select the value and click Go back.
- Functions show the correct result after you undo the removal of a join or a bundle.

#### Windows and tabs

- Command-W closes the About window when that window is in front.
- After a restart, you can continue to type in unfinished text.
- The active tab stays visible while other tabs load.
- A new window is no longer empty when a different window opens the same workspace.
- You can close a tab when its disk is not available.
- A question about a run stays open when you rename the workspace.
- Stop works immediately. Before, it could take two seconds.
- VoiceOver does not read hidden text. In Settings, it reads the name of a model first.

#### Files

- If macOS blocks a folder, the error shows which system setting to change.
- The log shows which values come from a file.
- If a different program changes your value in a file, you can type the new value to accept it.
- Excel files with many sheets update faster.
- File names with accents work correctly with Remove and Pull.
- Ference deletes the hidden file that stays after an interrupted write.

#### Command line

- Suggestions show only the bundles that a command accepts, and all available models.
- `select` accepts all names of a column, eg `bank.Unit price`.
- `look far` works immediately after `select`.
- Error messages are clearer, eg for an incorrect name or option, or a missing quotation mark.
- Commands no longer fail while a slow function runs.

#### Agents

- Questions from the agent stay valid after undo, redo, and a change of a bundle name.

## [0.2.0] - 2026-12-28

This is the first version. Download `Ference.app.zip`. It needs a Mac with Apple silicon and macOS 27 or later. See the [installation steps](https://github.com/ference-hq/ference#install).

### Added

- Workspaces in tabs and windows. Each workspace is a folder on the Mac.
- A canvas with tables, texts, prompts, and Lua functions, and joins between them.
- Columns with a type, eg date, money, or choice, and formulas in Lua for a column.
- Prompts that run on Claude with an API key. Corrections stay when a prompt runs again.
- CSV files, Excel files (`.xlsx`, `.xlsm`), emails (`.eml`), and text files, as links or copies.
- Dates, numbers, and currencies in the format of the region settings.
- Permission questions before a table or a text goes to Claude or an agent, and before a run above your level in Settings.
- Connect my Agent, for an agent such as Claude Code that builds in a workspace.
- A command line for all changes on the canvas.
- Undo and redo.
- Two examples, Cash and Next product, in File > Examples.
- Help for the selected item, and a tour of Cash.
- Report Issue, and the licences of the open-source components, in the Help menu.
