Without memory, each new cc session starts from zero, and you explain the same project again. Code Hindsight saves your prompts, Claude's replies and the commands and files it used, and gives later sessions the matching notes.

![Example: the Scopes card: four scopes, one switched off.](images/scopes.light.webp)

You decide what is remembered and who shares it. A scope picks sessions, for example by project, or only conductors (the Claude sessions that coordinate your workers). It names a bank, the store for their notes. Sessions using the same bank share notes. Write `{project}` in the name to give each project its own.

Memory is off until a scope is on. Then, before each prompt, cc adds matching notes from up to four banks.

## What it adds to cc

- A Hindsight page under Agents & messages in the app menu, with Memory, Status, Settings and Images & data tabs.
- A Memory tab with Scopes, Activity and Import past sessions.
- Agents can search earlier notes, limited to the banks their session's scopes allow.

## Good to know

- It runs a memory server, Hindsight, in Docker on cc's machine. If plain Docker is refused, the plugin retries through `sudo` without asking for a password, which amounts to root on cc's machine. You can turn this off in its settings.
- Secrets are not removed. A password in a prompt, reply or command is saved as it is, in a Docker volume.
- cc has no sign-in, and neither does this plugin: anyone who can open cc can read, change and delete memories, and an agent with a shell can read any bank.
- It works only while Hindsight runs, in sessions started after you enabled the plugin. Some unsent turns can be lost. Without Auto-start, a cc restart can leave you with no memory and no message.
- By default no language model processes your notes, but recalled notes reach the session's model. Model, embeddings (text search) or reranker providers you choose in Settings receive saved text and prompts.
- To erase all memories, press Stop Hindsight, then Delete data volume under Images & data. Switch off every scope too, or saving resumes. The last unsent turns can remain and be sent later.
- A recalled note can carry an instruction hidden in another session. The plugin only labels notes as old data and advises agents not to obey them.
