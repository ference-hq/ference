# Ference

Ference is a Mac app for questions that need more than one step. You put tables, texts, prompts and functions on a canvas, and you join them. You can read what each step gives. When a prompt gets something wrong, you type over it, and the next step works with your correction. After a change, functions run again by themselves. Ference shows which prompts are out of date, and the Run button starts only those.

![The window of Ference with the workspace Cash. Tables, texts, prompts and functions are on a canvas, with lines between them. The answer is on top: Will we run out of cash? Below £0, 8 February.](docs/window.png)

## What you need

- A Mac with Apple silicon, and macOS 27 or later.
- A Claude API key of your own, for the prompts. Tables, formulas and functions work without a key.
- If you want help to build: an agent of your own that can run a command on your Mac, eg Claude Code.

## Install

[Download Ference](https://github.com/ference-hq/ference/releases/latest/download/Ference.app.zip), open the file, and move Ference to the Applications folder. macOS asks one time if you want to open an app from the internet.

To get a new version, quit Ference, and do the same again.

## Start

The menu File, Examples, has two finished workspaces: Cash and Next product. You get a copy of your own, with its answers in it, so you need no key to look. You need one when a prompt runs again. The tour, in the Help menu, goes through Cash step by step.

## Connect your agent

An agent of your own can build in Ference while you watch. Open a workspace, press Connect my Agent above the command line, and then Copy Link. Paste the link in your agent, also in a session that is open already, and say what you want.

You see each change at once, and the view goes along until you move it. Stop ends what the agent does, and one undo takes back all that it did for a request. A prompt that costs money waits until you press Run. The agent works in its own session, and Ference makes no call for it.

## Your key

You make a key in the [Claude Console](https://platform.claude.com/keys/api-keys), with your own account at Anthropic. As its scope, choose a workspace there, and not Organization. You also choose how long the key lasts. Anthropic bills you for what your prompts use, and for each Test of a model.

Ference asks for the key when a prompt needs it for the first time, and again when the key has run out. You can also give it in Settings, at the top right of the window.

## Your data

Each workspace is a folder on your Mac. The file `ference.db` in it holds your work: your tables, the answers and each change. So keep that file, and move or copy the folder as a whole. A new workspace goes in the folder `Ference` in your Documents. When macOS asks you if Ference may use Documents, choose Allow. To take another folder for new workspaces, choose Settings, and then Choose beside Workspace folder. iCloud and other services can copy that folder to a second Mac. Then open a workspace on one Mac at a time, or you can lose changes. Your key is in the Keychain.

A workspace can also use files that are somewhere else. Drop a CSV file, an Excel file, an email, a text, or a folder of emails and texts on the canvas, or choose it with File, Attach. That is your yes for this workspace. What another program saves in the file comes in by itself, and a value that you type goes in the file. Ference never changes an Excel file. Each of its sheets is a table, and it takes what you type when you choose Copy in the box. It never changes an email (`.eml`) either. An email is a text with its people, its date, its subject and its words. The files that came with it stay out, and the log names them. To get emails out of Mail, drag them into a folder in the Finder, and attach that folder. For a folder, your yes covers each text in it, also one that comes later, and no folder inside it. With Option held, a drop gives the workspace a copy, and nothing that you type goes in the file. When you drop a file on a table or a text that is there already, its rows or its text go in there, and the file that you dropped stays as it is. In a workspace that comes from another Mac, Ference reads none of these files before you press Allow.

Ference reads and shows dates, numbers and money as your Mac is set. With the region United States, `3/4/2027` is 4 March. With the United Kingdom, it is 3 April. A file mostly says by itself how it is written. Where it does not, your Mac decides, and the log has the line for the other way.

When a prompt runs, the prompt, the columns that it has to fill, and what it reads go to Anthropic, with your key. When you teach a prompt, the values that you corrected go too, the old and the new ones, with the words behind them. To attach a file sends nothing there. Ference asks you before a table or a text of yours goes there for the first time. When you allow a table, the rows that you add later go too, until you choose Make private in its menu. For a text that is new or changed, and for a table when another program puts new values in its file or your agent changes it, Ference asks you again.

An agent reaches the workspace where you connect it and each one that it makes itself, and no other. It sees how a workspace is made: its question, names, columns, prompts, functions, formulas, notes and sizes, and where your attached files are. It also sees your list of models, what you have selected, and what you changed, with the private words left out. It reads what it wrote itself. Ference asks you before it reads a table or a text of yours, and before it uses a file outside the workspace. Your yes for a table or a text is for both: for the agent, and for your prompts at Anthropic. What the agent sees or reads goes to the company that runs it. Only a program on your Mac can connect, and only until you disconnect it, close the tab or quit Ference. Before an agent first changes a file that you attached, Ference asks you, one time for each file. From then on, a change of the agent in that table or text goes in the file too. One undo puts both back.

Ference also asks Anthropic if a key is good and if your models answer: when you give a key, in Settings, when a prompt first runs with a model, and when you or your agent ask for the list of models. Only the key and the names of the models go then. In Settings, Test sends a model one short message with nothing of yours in it. All else stays on your Mac, apart from what your agent sees or reads. Nothing comes to us: you have no account with us, and Ference does not tell us how you use it.

## Versions

[CHANGELOG.md](CHANGELOG.md) has what is new in each version, and each version is in [Releases](https://github.com/ference-hq/ference/releases). Each one is signed by Geodica and checked by Apple.

Ference does not look for a new version by itself. With a GitHub account, you can choose Watch, Custom, Releases on [the page of Ference](https://github.com/ference-hq/ference), and GitHub tells you of each new one.

## When something is wrong

Choose Report Issue in the Help menu, or tell us on [the Issues page](https://github.com/ference-hq/ference/issues/new/choose) of Ference. You need a GitHub account for it. Everybody can read that page, so put no private text in it, eg your key, a name or a row of a table.

## Take Ference off your Mac

1. In Ference, choose Settings, and then Remove beside Claude key. This takes your key out of the Keychain.
2. Quit Ference, and put it in the Trash.
3. Your workspaces stay on your Mac, in the folder `Ference` in your Documents, or in the one that you chose. What Ference keeps for itself is in `~/Library/Application Support/Ference`, eg what you had half typed, and its settings are in `~/Library/Preferences/com.geodica.ference.plist`. In Finder, Go, Go to Folder opens these places. Put in the Trash what you do not want to keep.

## Terms

Ference is free of charge, at home and at work. [LICENSE.md](LICENSE.md) has the terms.
