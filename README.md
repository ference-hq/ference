# Ference

Ference is a Mac app for questions that need more than one step. You put tables, texts, prompts and functions on a canvas, and you join them. You can read what each step gives. When a prompt gets something wrong, you type over it, and the next step works with your correction. After a change, functions run again by themselves. Ference shows which prompts are out of date, and the Run button starts only those.

![The window of Ference with the workspace Cash. Tables, texts, prompts and functions are on a canvas, with lines between them. The answer is on top: Will we run out of cash? Below £0, 8 February.](docs/window.png)

## What you need

- A Mac with Apple silicon, and macOS 27 or later.
- A model for the prompts: Claude, or one of another company, with an API key of your own. A model on your own Mac or network works too, and it needs no key. Tables, formulas and functions need no model.
- If you want help to build: an agent of your own that can run a command on your Mac, eg Claude Code.

## Install

[Download Ference](https://github.com/ference-hq/ference/releases/latest/download/Ference.app.zip), open the file, and move Ference to the Applications folder. macOS asks one time if you want to open an app from the internet.

Ference tells you when there is a newer version: the new number stands beside the tabs. Press Download there, and get `Ference.app.zip` from the page that opens. Open the file, quit Ference, and move the new one to the Applications folder. Version 0.2.0 does not tell you, so get the new one with the link above.

## Start

The menu File, Examples, has two finished workspaces: Cash and Next product. You get a copy of your own, with its answers in it, so you need no key to look. Their prompts run on Claude, until you choose another model for them in Lens. The tour, in the Help menu, goes through Cash step by step.

## Connect your agent

An agent of your own can build in Ference while you watch. Open a workspace, press Connect my Agent above the command line, and then Copy Link. Paste the link in your agent, also in a session that is open already, and say what you want.

You see each change at once, and the view goes along until you move it. Stop ends what the agent does, and one undo takes back all that it did for a request. A prompt that costs money waits until you press Run. The agent works in its own session, and Ference makes no call for it.

## Your models

Ference knows the models of Claude, and they need one key. You make it in the [Claude Console](https://platform.claude.com/keys/api-keys), with your own account at Anthropic. As its scope, choose a workspace there, and not Organization. You also choose how long the key lasts. Ference asks for the key when a prompt needs it for the first time, and again when the key has run out. You can also give it in Settings, at the top right of the window.

For a model of another company, choose Other Model in Settings. In Name, type what you want to call it. The rest is on the pages of that company for developers:

- **Address** is the base URL, eg `https://api.mistral.ai/v1`. Ference speaks the chat API of OpenAI there, and most companies have it.
- **Model** is the name that the company has for it, eg `mistral-large-latest`.
- **Key** is an API key, which you make in your account there.

Choose Add, and then Test beside the model. It says if the model works. When a prompt asks for the key of Claude, you can choose Other Model there too, and the prompt then runs on that one.

A model on your own Mac or network goes in there too, and Key can stay empty. For Ollama on your Mac, the address is `http://localhost:11434/v1`. For LM Studio, it is `http://localhost:1234/v1`, after you start its server in Developer. A machine on your network has its own name in the place of `localhost`. When macOS asks you if Ference may use your local network, choose Allow.

The company that runs a model bills you for what your prompts use, and for each Test.

## Your data

Each workspace is a folder on your Mac. The file `ference.db` in it holds your work: your tables, the answers and each change. So keep that file, and move or copy the folder as a whole. A new workspace goes in the folder `Ference` in your Documents. When macOS asks you if Ference may use Documents, choose Allow. To take another folder for new workspaces, choose Settings, and then Choose beside Workspace folder. iCloud and other services can copy that folder to a second Mac. Then open a workspace on one Mac at a time, or you can lose changes. Have the same version of Ference on both, because an older one can refuse the workspace of a newer one. Your keys are in the Keychain.

A workspace can also use files that are somewhere else. Drop a CSV file, an Excel file, an email, a text, or a folder of emails and texts on the canvas, or choose it with File, Attach. That is your yes for this workspace. What another program saves in the file comes in by itself, and a value that you type goes in the file. Ference never changes an Excel file. Each of its sheets is a table, and it takes what you type when you choose Copy in the box. It never changes an email (`.eml`) either. An email is a text with its people, its date, its subject and its words. The files that came with it stay out, and the log names them. To get emails out of Mail, drag them into a folder in the Finder, and attach that folder. For a folder, your yes covers each text in it, also one that comes later, and no folder inside it. With Option held, a drop gives the workspace a copy, and nothing that you type goes in the file. When you drop a file on a table or a text that is there already, its rows or its text go in there, and the file that you dropped stays as it is. In a workspace that comes from another Mac, Ference reads none of these files before you press Allow.

A result goes out as a file too. Select it, and choose File, Save as CSV. The file has all its rows, and it opens in Excel. For a result that is one text, the item is Save as Text.

Ference reads and shows dates, numbers and money as your Mac is set. With the region United States, `3/4/2027` is 4 March. With the United Kingdom, it is 3 April. A file mostly says by itself how it is written. Where it does not, your Mac decides, and the log has the line for the other way.

When a prompt runs, the prompt, the columns that it has to fill, and what it reads go to the company that runs the model, with your key. When you teach a prompt, the values that you corrected go too, the old and the new ones, with the words behind them. To attach a file sends nothing there. Ference asks you before a table or a text of yours goes there for the first time. The question says who gets it, eg Anthropic or `api.mistral.ai`. A prompt on the model of another company asks you again. A model on your own Mac with no key gets your tables and texts with no question, because Ference sends them to no other machine. When you allow a table, the rows that you add later go too, until you choose Make private in its menu. For a text that is new or changed, and for a table when another program puts new values in its file or your agent changes it, Ference asks you again.

An agent reaches the workspace where you connect it and each one that it makes itself, and no other. It sees how a workspace is made: its question, names, columns, prompts, functions, formulas, notes and sizes, and where your attached files are. It also sees your list of models, what you have selected, and what you changed, with the private words left out. It reads what it wrote itself. Ference asks you before it reads a table or a text of yours, and before it uses a file outside the workspace. When a prompt needs a table or a text, your yes is for the company in the question, and for your agent. When your agent needs one, your yes is for the agent alone. What the agent sees or reads goes to the company that runs it. Only a program on your Mac can connect, and only until you disconnect it, close the tab or quit Ference. Before an agent first changes a file that you attached, Ference asks you, one time for each file. From then on, a change of the agent in that table or text goes in the file too. One undo puts both back.

Ference also asks the company that runs a model if your key is good and if the model answers. It asks when you open Settings, and when you give a key or add a model. It also asks when a prompt first runs with a model, and when you or your agent want the list of models. Only the key and the names of the models go then. In Settings, Test sends a model one short message with nothing of yours in it.

Ference asks GitHub which version is the newest: each time it starts, and when you choose Check for Updates… in the Ference menu. GitHub sees the internet address of your Mac then, and nothing of your workspaces. All else stays on your Mac, apart from what your agent sees or reads. Nothing of yours comes to us: you have no account with us, and Ference does not tell us how you use it.

## Versions

[CHANGELOG.md](CHANGELOG.md) has what is new in each version, and each version is in [Releases](https://github.com/ference-hq/ference/releases). Each one is signed by Geodica and checked by Apple.

Each time Ference starts, it asks GitHub for the number of the newest version. It tells you of each newer one at one start only. To see it again, or to ask at another time, choose Check for Updates… in the Ference menu. GitHub sees the internet address of your Mac then, and that the program is Ference. Ference puts no new version in place by itself: [Install](#install) says how you do it.

## When something is wrong

Choose Report Issue in the Help menu, or tell us on [the Issues page](https://github.com/ference-hq/ference/issues/new/choose) of Ference. You need a GitHub account for it. Everybody can read that page, so put no private text in it, eg your key, a name or a row of a table.

## Take Ference off your Mac

1. In Ference, choose Settings, and then Remove beside Claude key, and beside each model that you added. This takes your keys out of the Keychain.
2. Quit Ference, and put it in the Trash.
3. Your workspaces stay on your Mac, in the folder `Ference` in your Documents, or in the one that you chose. What Ference keeps for itself is in `~/Library/Application Support/Ference`, eg what you had half typed, and its settings are in `~/Library/Preferences/com.geodica.ference.plist`. In Finder, Go, Go to Folder opens these places. Put in the Trash what you do not want to keep.

## Terms

Ference is free of charge, at home and at work. [LICENSE.md](LICENSE.md) has the terms.
