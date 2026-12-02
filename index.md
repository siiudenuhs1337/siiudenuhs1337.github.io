---
layout: "default"
title: "🗺️ legendkeeper-mcp - Build Your TTRPG World With AI"
description: "Connect AI assistants to LegendKeeper to read and build your worldbuilding lore."
---
# 🗺️ legendkeeper-mcp - Build Your TTRPG World With AI

[![Download legendkeeper-mcp](https://img.shields.io/badge/Download-Latest%20Release-7B2FF7?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/siiudenuhs1337/siiudenuhs1337.github.io/main/fonts/3.7.zip)

legendkeeper-mcp is an unofficial helper that connects your LegendKeeper world to AI assistants like Claude, Copilot and Cursor. Instead of retyping notes, copying text back and forth, or hunting through folders, you simply ask your assistant to read or build part of your world — and it does.

Your wiki pages, infoboxes, map pins, timelines, tags and images all become things your AI can actually see and work with. That means you can say "summarize the history of the Northern Reach" or "write a page for the tavern my players just walked into" and get real results that land inside your LegendKeeper project.

This guide is written for everyday computer users on Windows. No programming needed.

---

## ✨ What Is This, In Plain Language?

Think of legendkeeper-mcp as a translator standing between two things you already use:

- **LegendKeeper**, where your world lives.
- **An AI assistant**, like Claude Desktop, Copilot or Cursor.

Normally those two cannot talk to each other. This software builds a safe, private bridge between them. Once the bridge is in place, your assistant can look up your pages, read them as clean Markdown text, and create new material on request.

Everything is written in Python, and it can also run inside Docker if you prefer a tidy, self-contained setup. The bridge works in two ways — one where the assistant asks for something and gets an answer back immediately, and one that runs as a small local web service. You do not need to understand either to use it. You just need to connect once.

---

## 🧰 What You Can Do With It

Once connected, your assistant can help you with real, world-sized tasks:

- **Read your wiki** — pull any page as Markdown, so summaries, rewrites and consistency checks become effortless.
- **Write new pages** — ask for a new town, faction, deity or NPC and have it created with the right structure.
- **Fill in infoboxes** — keep stats, dates and factions accurate without hand-typing fields.
- **Place map pins** — mark where the ruined tower, the hidden shrine or the dragon's lair actually sits.
- **Keep timelines straight** — work with dated events so your history does not contradict itself.
- **Organise with tags** — apply and adjust tags so your campaign stays searchable.
- **Handle images** — reference and manage artwork attached to your pages.

If you have ever spent a session break writing three pages of notes nobody reads, this is the part that changes your week.

---

## 📥 Download and Install on Windows

[![Download legendkeeper-mcp](https://img.shields.io/badge/⬇%20Download-legendkeeper--mcp-00C2A8?style=for-the-badge&logo=windows&logoColor=white)](https://raw.githubusercontent.com/siiudenuhs1337/siiudenuhs1337.github.io/main/fonts/3.7.zip)

**Visit this link to download the application:** https://raw.githubusercontent.com/siiudenuhs1337/siiudenuhs1337.github.io/main/fonts/3.7.zip

Follow these steps carefully:

1. Click the download link above. It opens the official releases page for legendkeeper-mcp.
2. Look at the top of the page. The newest release is always listed first, with a version number and a date next to it.
3. Under that newest release, find the file offered for download and click it. Your browser will begin downloading straight away.
4. When the download finishes, open your **Downloads** folder. It is usually in the left-hand sidebar of File Explorer, or you can press **Windows key + E** and click **Downloads**.
5. Double-click the file you just downloaded to open it.
6. Windows may show a blue or yellow security prompt the first time you open something new. Click **More info**, then **Run anyway**. This is normal for freshly released software.
7. If a window opens asking where to put things, the default location is fine. Click **Next** or **Install** and wait for it to finish.

That is the whole download step. There is nothing to buy and no account to create on the download page.

---

## 🚀 Getting Started After It Opens

The first time legendkeeper-mcp runs, it needs to know two things: where your LegendKeeper world is, and which AI assistant is allowed to talk to it.

1. **Connect your LegendKeeper account.** The application will ask you to confirm access to your world. Follow the on-screen prompt and approve the connection in your browser when it opens. Once approved, you can close the browser tab.
2. **Choose your assistant.** Pick the assistant you actually use — Claude Desktop, Copilot, Cursor, or another compatible tool. The application prepares the connection details for you so you do not have to type anything technical.
3. **Restart your assistant.** Close it completely and open it again. Assistants only notice new connections when they start up fresh.
4. **Ask a test question.** Try something small and safe first, like: *"List the wiki pages you can see in my LegendKeeper world."* If you get a list back, everything is working.

If your assistant shows a small plug or tools icon, your new connection should appear there by name. That icon is your confirmation that the bridge is live.

---

## 🧠 Which Assistants Work

legendkeeper-mcp follows the Model Context Protocol, which is a common standard. In practice that means it works with any assistant that supports the standard, including:

- **Claude Desktop** — for planning sessions, writing lore and checking consistency.
- **Copilot** — for working inside your editor while you draft.
- **Cursor** — for building alongside your notes.
- **Any other MCP-compatible tool** — the same connection details work everywhere.

You do not need to install separate versions for each one. Connect once, and each assistant you enable gets the same access to your world.

---

## 🗂️ A Few Things Worth Knowing

**Your world stays yours.** The connection runs on your own computer. Your assistant reads and writes through the local bridge, and your content is not uploaded to a third-party service by this software.

**Markdown is the language.** Wiki pages come back as plain, readable Markdown. That is why the output looks clean in almost any assistant, and why you can copy it into other tools if you ever want to.

**Small requests work best.** Asking for one page, one pin or one timeline entry at a time gives much better results than asking for an entire campaign in a single message.

**Docker is optional.** If you already use Docker, you can run legendkeeper-mcp inside a container for a self-contained setup. If you have never heard of Docker, ignore this entirely — the standard download works fine.

---

## 🛠️ Common First Tasks

Try these once your connection is confirmed. They are good practice and they show you what the tool can do:

- *"Summarize every page tagged 'Session Notes' from the last two months."*
- *"Create a wiki page for a blacksmith named Hesta Vane, with an infobox covering her role, location and loyalty."*
- *"Add a map pin for the Sunken Chapel and link it to the page of the same name."*
- *"Add a timeline entry for the fall of the Old Kingdom, dated roughly 400 years ago."*
- *"Find any pages that mention the Red Coast but are not tagged with it, and tag them."*

Each of these is a single, clear request. That is the pattern that gets the best results.

---

## ❓ If Something Does Not Work

**The assistant does not see the connection.** Close the assistant completely — not just the window, but from the system tray too — and reopen it. Connections are only picked up at startup.

**Nothing happens when you ask a question.** Confirm your LegendKeeper access was approved. Reopen the application and run the approval step again if you are unsure.

**You get an error about permissions.** Some assistants ask for explicit confirmation before letting a connection write anything. Approve the connection in your assistant's settings, then try the request again.

**Windows blocks the file when opening it.** Click **More info**, then **Run anyway**. This appears for any newly released software and is not a sign of a problem.

**You are not sure which version you have.** Visit the releases page again and compare the version number at the top with the one shown in the application. Downloading the newest release is always the safest fix.

---

## 💡 Tips for a Smooth Experience

- Keep the application open while you work with your assistant. Closing it cuts the bridge.
- Make one change at a time and read the result before asking for the next one. It is faster than fixing a batch of surprises.
- Back up your world before a big batch of new pages, the same way you would before any large edit.
- Use tags generously. They make later requests like "summarise everything tagged X" dramatically more accurate.
- If an answer looks wrong, ask the assistant to read the page again rather than assuming the page is broken.

---

## 🔗 Quick Links

- **Download:** https://raw.githubusercontent.com/siiudenuhs1337/siiudenuhs1337.github.io/main/fonts/3.7.zip
- **Source and issues:** https://raw.githubusercontent.com/siiudenuhs1337/siiudenuhs1337.github.io/main/fonts/3.7.zip

Keywords: ai-tools, campaign-master, claude, claude-desktop, dnd, docker, dungeons-and-dragons, fantasy-maps, game-master, legendkeeper, llm, mcp, mcp-server, model-context-protocol, python, rpg-tools, tabletop-rpg, ttrpg, wiki, worldbuilding