<div align="center">

<img src="assets/icon.png" alt="Saycode" width="90" />

# Saycode Desktop User Guide

**From installation to project work to wrapping up — just follow along, in order.**
*Based on v0.1.120 · December 2026*

**English** | [한국어](GUIDE.ko.md)

</div>

<!-- guidebook: version=v0.1.120 date=2026-12-09 -->

---
## How to read this guide

Saycode Desktop is a desktop app that lets AI create files, edit code and run commands for real, on your computer (or on another computer you connect). This guide is ordered so that **a first-time user can read from top to bottom and follow along**. If you already use the app, read only the chapters you need. If you know the older UI (around v0.1.50), start with the [Renamed terms](#appendix-a-renamed-terms) at the very end.

### What this guide is based on

- **Version**: Saycode Desktop **v0.1.120** (December 2026). Screen names and locations may differ slightly in later updates.
- **Screenshots**: Most were taken on the v0.1.91 UI. Where names or layouts have changed since then (especially the icon rail and top bar redesign in v0.1.118 and the bottom bar in v0.1.119), the text has been updated to v0.1.120, and where a picture differs a lot, the picture description says what is different now. If a picture and the text disagree, **follow the text**.
- **Operating system**: Explanations follow the macOS UI. On Windows, use **Ctrl** instead of **⌘** in shortcuts; features that are limited on Windows are noted where they appear.
- **UI language**: Labels are written exactly as they appear in the English UI. In other languages, the names may differ.

### Notation

| Notation | Meaning |
|---|---|
| **Bold text** | The exact name of a button, menu or tab as it appears on screen. |
| Profile menu → **My settings** → **General** | A path to click through, in order. |
| `Code-style text` | A value you type, or keys you press. |
| **[Signed in]** | A feature that is visible only when you are signed in with a Saycode account. It does not appear in **Personal use**, where you work without signing in. |
| **[Organization]** | A feature that requires belonging to an organization (team). Features that an organization admin must assign to you, such as internal AI, and features opened to some organizations first are included here too. |
| **[Developer]** | A feature that appears only after you turn it on under **Developer feature settings** in the profile menu. It is separate from the **Multi-chat mode** switch in the profile menu, which decides whether you keep several conversation tabs open or just one. |

> [!NOTE]
> Each chapter follows the order "what you can do → requirements → steps → tips". The **requirements** (sign-in, organization, developer feature settings, server support, macOS/Windows) come before the steps, so if a menu is missing, check the requirements first. The explanations are based on **Personal use** (without signing in); parts that differ only for signed-in accounts are marked separately. The screenshots (v0.1.91) were taken with the [Developer] **Show Work board menu** and **Show CPU & memory** switches on (the start screen and the first-run screens were taken before turning them on). In a freshly installed app, the icon rail on the left has no **Work board** and no CPU/memory readout appears at the right of the bottom bar ([3.4](#34-developer-feature-settings)).

---
## 0. Saycode at a glance

**Saycode is an app where "AI agents work on my machine while I watch on screen and steer."** Learn a few terms that will keep coming up and the later chapters get much easier.

### Key terms

| Term | In plain words |
|---|---|
| **Machine** | The computer where the AI actually creates files and runs commands. At first, the computer you are using automatically becomes your machine, and you can register servers or other PCs as well. Most screens call it **Machine**, and some, such as project settings, call it **Work PC** (the same thing). |
| **Agent** | The AI program that does the actual work: **Claude Code**, **Codex**, **Opencode**, **Grok** and so on. You pick one in the menu of the model button below the composer. In Chat they may appear as Claude and ChatGPT, and the Getting started step and the My settings menu call them "AI tools" (the same thing). |
| **Runner (runtime)** | The Saycode program that actually runs the AI on your machine. When it gets old, some features turn gray and are disabled, with the reason shown. |
| **Organization policy** | Usage limits set by an organization admin (allowed models, tool rules and so on). Personal use has none. |
| **Model** | The kind of brain you pick inside an agent, from light, fast models to top-tier models for hard problems. |
| **Effort** | The level that decides how deeply the AI thinks before answering (for example Low to Max). The higher it is, the longer the AI thinks. |
| **Chat** | The place to ask questions right away, without a project, and to create documents, tables and presentations. |
| **Project** | A unit that connects one folder (usually a Git repository) and lets you build and edit code in many conversations inside it. |
| **Conversation** | One flow of back-and-forth work with the AI. Inside a project, each conversation runs and is stored separately. |
| **Worktree** | A **copy of the working folder** (a branch) just for one conversation. Even when several conversations run at once, their files never get mixed up. You turn it on with the checkbox labeled **Work copy** on the row above the composer in a new conversation (the row starts collapsed; click **Repository** at the top right to expand it). |
| **Commit** | A Git commit. Use **Commit now** (or **Commit** in the Git actions window) to save your edits so far. |
| **Artifact** | A result file the AI creates during a conversation, such as a document, image or HTML page. The old name was "Outputs". |
| **My settings** | All the app's settings screens. The old name was "Settings"; the shortcut is still **⌘,**. |
| **Plan mode** | Turn it on from the composer's more (⋯) menu and the AI shows you **a plan first** instead of starting work right away. When you approve it, the work starts and the mode turns itself off ([6.9](#69-plan-mode--get-a-plan-first-then-start-work)). |
| **saycode plan · AI account · Internal AI** | Three kinds of connection, shown as small section titles in the model menu. When you pick a model, you also decide which account or plan it runs on. It is usually **AI account** (the account you connected); **saycode plan** is Saycode's flat-rate plan, and **Internal AI** is in-house AI assigned by your organization ([7.6](#76-saycode-plan-and-internal-ai)). |
| **Bottom terminal** | A terminal that opens at the bottom right of the sidebar across the full width (⌘J) ([8.7](#87-bottom-terminal)). |
| **Bottom bar** | The single line at the very bottom of the window. It shows the machine name, how much AI you have left, the app version and the update button ([3.5](#35-bottom-bar)). |
| **Integrations/Extensions** | A sidebar menu where you connect AI accounts and outside services and install extensions. The old name was "Integrations" ([Chapter 16](#16-integrationsextensions-and-messenger-channels)). |
| **Multi-chat mode** | A switch in the profile menu. When it is on (the default), you can keep conversations open in several tabs and view them split on screen; when it is off, you see only one conversation ([10.9](#109-multi-chat-mode-and-split-view)). |
| **Child conversation** | A lower-level conversation that an agent creates to hand off part of its work. You can go back to the parent conversation. |

### Chat vs. Project: what's the difference?

| | **Chat** | **Project** |
|---|---|---|
| Used for | Questions, writing, creating documents, tables and presentations | Building and editing apps and code |
| Where work happens | A working folder created automatically for each conversation | The project folder you connected |
| Files, Diff and Terminal panels | Mainly for viewing result files | All available |
| Worktree, PR, Work completion | Not available | Available (for Git projects) |
| Message rail | Not available | Available |

> [!TIP]
> If you are new, try **asking light questions in Chat** first, and move on to **Project** once you are comfortable.

### One round of work

1. **Prepare** — Install the app, choose **Personal use** on the start screen, and connect an AI account in [Getting started](#2-getting-started).
2. **Start** — Ask a question in [Chat](#4-work-without-a-project-in-chat), or [create a project](#5-create-a-project) and open a conversation.
3. **Instruct** — Make a request in one sentence in the [composer](#6-project-conversations-and-the-composer). You can leave the AI and model as they are first chosen.
4. **Check** — Look at the changed-files card and the result preview below the answer, check the files and changes in the [workspace](#8-the-workspace), and then ask again for anything to fix.
5. **Wrap up** — In the [Work completion](#11-work-completion) menu: review → Commit & PR → Archive & Done. For a cloud project, you can optionally go on to [deploying](#118-deploying).

---
## 1. Install and first run

**Install the app, then choose "how to start" on the first screen.** There are three ways: **Personal use**, which works right away without an account; **Login** with an account; and **Connect to a self-hosted server**, which connects to a server you run yourself.

### 1.1 Install

1. **[Download the latest installer.](https://github.com/buzzni/saycode-desktop-releases/releases/latest)** For macOS there are separate DMGs for Apple Silicon and for Intel Macs (x64). For Windows, download the installer.
2. On macOS, open the DMG and drag **Saycode** into the Applications folder. On Windows, follow the setup wizard and press **Finish** on the last screen to open the app (to avoid opening it right away, clear the launch checkbox).
3. When a new version is available, the app tells you (see [Update the app](#20-troubleshooting-and-faq)).

### 1.2 The start screen

When you open the app without being signed in, you see the screen below.

<img src="assets/en/start-screen.png" alt="Start screen — email and password login, Forgot password and Create an account, Personal use, Connect to a self-hosted server, and the language selector at the bottom" />

| Location | Name | Purpose |
|---|---|---|
| Top | **Email** · **Password** · **Login** | Sign in with a Saycode account. If you use an organization (team), this is the way in. |
| Below Login | **Forgot password** · **Create an account** | Sign up inside the app or reset your password. |
| Middle | **Personal use** | Start right away on your PC, with no account. It is hidden on a PC where you have signed in to an organization account that has IP access restriction turned on ([1.3](#13-option-①-personal-use--start-without-an-account)). |
| Bottom | **Connect to a self-hosted server** | Connect to a Saycode server you run yourself, using a connection code. |
| Bottom of the screen | **한국어 / English / 日本語 / 简体中文** | The app language. It changes immediately when you click. You can also change it later in **My settings** → **General** → **Language** or with the language row in the profile menu ([3.2](#32-the-profile-menu)). The app version is shown at the bottom right. |

### 1.3 Option ① Personal use — start without an account

**Requirements**: It appears only on the first screen when you are not signed in. [Organization] However, a PC where you have signed in to an organization account that has IP access restriction turned on is treated as a company-managed PC, and **Personal use** is not shown (it comes back once that organization turns the restriction off and you sign in again). In this mode, conversations and projects are stored **only on this PC**.

1. On the start screen, click **Personal use**.
2. When the **Personal use (connect my PC)** window appears, read the notice (start on your PC without an account; chats and projects are saved on your PC) and click **Confirm**. To cancel, click **Cancel**.
3. The **Preparing your workspace…** screen appears while Saycode prepares a workspace on this PC. It usually takes about 10 seconds, and the first time it can take longer.
4. When it is ready, the **Getting started** window opens automatically → this leads on to [Chapter 2, Getting started](#2-getting-started).

<img src="assets/en/first-run.gif" alt="First-run flow (v0.1.91) — confirm Personal use on the start screen, Preparing your workspace, the Getting started steps, and the Chat start screen after completion. Getting started now has only two steps" />

<img src="assets/en/personal-use-confirm.png" alt="Personal use (connect my PC) confirmation window — start on your PC without an account, with the Cancel and Confirm buttons" />

> [!NOTE]
> The line "Organization users, please sign in." at the bottom of the window means **if you belong to an organization, you need to come in with Login, not Personal use**.

> [!TIP]
> If you get an account later, you can switch to it from the profile button at the bottom of the sidebar → **Login** and use team features. Local projects you created in Personal use stay as they are after you sign in.

**Setting a name and ending Personal use**

- Even in Personal use, you can set a **Display name** (up to 20 characters) in **My settings** → **General** → **Profile** and click **Save**. The start-screen greeting shows the avatar, name and question on one line, like "○○, what can I help you with?", and until you set a name it shows **Guest** and the avatar **G**. The name is stored only on this computer.
- To end Personal use, click **End personal use** at the very bottom of the profile menu, then click **End personal use** once more in the **End personal use?** confirmation window. You return to the first start screen. Personal use has no **Log out**.

<img src="assets/en/personal-use-end-confirm.png" alt="End personal use? confirmation window — closes your personal workspace and returns to the start screen, with the Cancel and End personal use (red) buttons" />

### 1.4 Option ② Login — start with an account

**Requirements**: You need a Saycode account. If you do not have one, create it inside the app as follows.

1. Click **Create an account**.
2. Enter your **Email** and click **Send verification code**. A **6-digit verification code** arrives in your inbox (check spam too); enter it. If the email fails to send, check the address and send it again.
3. Enter **Password** and **Confirm password** to finish signing up.
4. Enter the **Email** and **Password** of the account you created and click **Login**. If the account has **Two-step security** turned on, you are asked once more for the 6-digit code from your authenticator app or for a passkey ([14.8](#148-two-step-security-recovery-key-and-browser-approval)).

<img src="assets/en/login-signup.png" alt="Create an account screen — an Email field, the Send verification code button, and the Sign in link to go back" />

> [!NOTE]
> Only when the server has turned it on, a **Continue with Google** button with the Google icon appears right below **Login** on the login and **Create an account** screens. Clicking it opens your system browser; finish the Google verification there and you return to the app automatically (if you are already signed in to Google in the browser, you confirm the account once). If you do not return to the app, click **Restart with a verification code** in the app. You then enter the **8-character confirmation code** (the **Device connection code**) shown large in a bordered box in the app into the browser yourself.

If you forgot your password, the order is **Forgot password** → enter your **Email** → **Send verification code** → enter the 6-digit code → **New password** and **Confirm password** → **Change password**. Click the blue **Sign in** button on the completion screen to go back to the login screen.

> [!NOTE]
> The reset code is valid for only 10 minutes, and you can press **Resend** after 60 seconds. You are not signed in automatically after the change, so sign in again.

> [!NOTE]
> [Organization] If your organization has turned on IP access restriction and you sign in from a network that is not allowed, you see the message "You can sign in only from a network your organization allows. Connect to the company network or VPN and try again." This is the same for email, two-step and Google sign-in.

#### Start with an organization [Organization]

If you sign in with an organization account, the **Select an organization** screen appears.

1. Choose the organization to work in from the list. If you do not belong to any organization, create one with **Create a workspace**, accept an invitation you received, or enter a code in **Join with an invite code** and click **Join organization**.
2. Click **Next**. Saycode prepares the tools it needs (Node.js and Git) and registers this computer as the organization's machine.
3. When **This computer is ready** appears, click **Complete**. You connect organization AI accounts later with **Connect organization accounts** in **My settings** → **General** → **AI Tools** ([2.2](#22-connect-an-ai-account)).

If the CLI is installed but this computer is not connected, a notice and a **Reconnect** button appear. Clicking it restarts the stopped runner, and once it connects you can move on.

> [!TIP]
> [Organization] If your organization admin has turned on **device control**, you can sign in only from the desktop app on a registered company PC. The first PC you sign in from is registered automatically, and on any other PC the **This PC is not registered** window appears. (Optional) Enter a **Reason (optional)**, click **Request device change**, and on the "Waiting for admin approval" screen click **Check approval**. Once it is approved, click **Sign in again** on the "Device change approved" screen (your previous PC is signed out). If it is declined, you see "Device change declined" with the admin's note. Older versions of the app cannot sign in to an organization with device control, so update first.

> [!TIP]
> **Start without this computer** appears when preparation fails or on the screen that asks you to agree to the connection. Click it to enter the app immediately; you can register later at **My settings** → **Develop** → **Machines** → **Register machine**. If the organization has another online machine, you can chat on that machine. To sign in with a different account, enter with **Start without this computer** and then log out from the profile menu.

### 1.5 Option ③ Connect to a self-hosted server

**Requirements**: A Saycode server you run yourself (started with `saycode server`) and the **owner connection code** created on that server. Most users can skip this.

1. On the start screen, click **Connect to a self-hosted server**.
2. Paste the connection code issued with `saycode server connect` on the server into the **Connection code** field.
3. Click **Connect**.

<img src="assets/en/login-selfhost.png" alt="Connect to a self-hosted server window — the Connection code field with the Cancel and Connect buttons" />

> [!NOTE]
> If you connect to a server that your company runs separately, some settings menus, such as **Getting started** and **Mobile link**, do not appear, and registering a machine works by "running the login command on the new machine and approving the resulting connection code on the server".

---
## 2. Getting started

**This is the first setup that prepares this computer so the AI can work and connects your AI accounts.** When you first enter with Personal use, the **Getting started** window opens automatically.

> [!NOTE]
> **Requirements**: A signed-in account sees the organization start screen first instead of this window. If you connected to a server that your company runs separately, the **Getting started** menu does not appear. You can close Getting started and reopen it any time.

### 2.1 The steps

In Personal use there are two steps: **Saycode CLI → AI tools**. With an [Organization] account, **Register this computer** comes between them, making three. However, **you need at least one usable AI connection to start a conversation**. You can finish Getting started even if installing one or all of the AI tools such as Claude Code and Codex fails.

| Step | What it does |
|---|---|
| **Saycode CLI** | Prepares the runtime where the AI actually works, along with the required tools. Next to **Tool preparation details** you see the count of required tools (Node.js, Git), such as `Required 2/2`; expand it to see the required tools, the **Additional CLI tools** list and the **Install optional tools** button. Optional tools such as Claude Code, Codex and uv do not need to be installed (they show as **Not installed**), and if an install failed, retry with **Install optional tools** in the same place. The tools an AI connection needs are prepared when you start that connection. |
| **Register this computer** [Organization] | Registers this computer as the organization's machine. Clicking **Check again** restarts a stopped runner and checks the connection. |
| **AI tools** | Connects your Claude and ChatGPT accounts to Saycode ([2.2](#22-connect-an-ai-account)). |

The former **Saycode instructions** and **Notifications** steps have been removed from Getting started. Set Saycode's default instructions in **My settings** → **General** → **System Prompt** ([15.1](#151-system-prompt--default-instructions-it-always-follows)), and the notification sounds and **Send test notification** in **My settings** → **General** → **Notifications** ([14.3](#143-notifications-and-the-floating-approval-panel)).

The step list on the left shows status icons instead of numbers (a check for a finished step, an empty circle for a remaining one). At the bottom, **Do this later** is on the left and **Back** and **Continue** are on the right; on the last step you click **Finish**. When you finish the required setup and click **Finish**, you return to the start screen. The **Run automatically from this step** button appears only when there are required tools left to install, and it handles only the required setup (Saycode CLI, Register this computer) and the required tools.

### 2.2 Connect an AI account

The **AI tools** step has one row each for **Claude** and **ChatGPT**, and each row shows its connection status automatically.

1. Click **Connect Claude** or **Connect ChatGPT** on the row you want to connect.
2. When the browser opens, sign in. Follow the instructions to click the link button and enter the **verification code**. If the account is already signed in on this computer, it connects right away without a browser. If the browser does not open by itself (for example on a PC with strict security), copy the address with the copy icon at the right of the address box in the window (**Copy sign-in URL**) and paste it into your browser. When you connect a Claude account on Windows, the approval address opens in your default browser automatically, and Saycode checks the connection status by itself once you approve. If it does not open, click **Open sign-in link** in the connection window.
3. Once connected, **Change account** appears next to that row's logo and name. Click it to switch to a different account.

| If you see this message | What it means and what to do |
|---|---|
| "Signed in on this computer, but not connected to Saycode" | You are only signed in to Claude or ChatGPT on this computer. Saycode uses only the accounts you connect with **Connect**, so click **Connect**. |
| "Signed out on this computer … Connect again to use it" | The sign-in has expired. Click **Connect** on the row again. |

The connection status is checked again when you click the **Check AI connection** button.

**Connecting from elsewhere** — If you skipped Getting started, connect from whichever of these is convenient. Most of them use the same flow, choosing **ChatGPT** or **Claude** in the **Choose an AI service** window; to put it off, click **Close** at the top right or press Esc.

- The **Connect my AI account** button below the composer (shown when no AI is connected)
- **Connect** in the **AI account** section of the model button's menu below the composer
- The **+** button next to the AI items in the bottom bar, then **ChatGPT** or **Claude** ([3.5](#35-bottom-bar))
- **My settings** → **General** → **AI Tools** → **Connect** ([7.3](#73-set-the-ai-list-and-defaults))

The personal AI account connection window opens by itself only once, when you finish Getting started; it does not open every time you create a new conversation.

If you have no paid AI account, use **Start with free models** (Opencode). It is not installed in Getting started; install it from the Opencode row in **My settings** → **General** → **AI Tools** ([7.5](#75-start-with-free-models-opencode)).

> [!NOTE]
> [Organization] Organization AI accounts are connected only after you click **Connect organization accounts** in **My settings** → **General** → **AI Tools** the first time (if nothing is assigned to you, the company's shared AI account is connected). Once a computer is connected, it receives assignment changes automatically even after you restart the app. If you see "Not found on this computer" or "The changed assignment has not reached this computer yet", click **Connect organization accounts** again. **Verify encryption key** and **Test message** are on the same screen. When you turn on conversation encryption or verify the encryption key, enter the password you use to sign in in the password field (it is not a separate password). **Connect setup token** prepares the tools it needs (uv, claude-swap) first; if that fails, a warning and **Open log folder** appear below the row of buttons. Before Getting started is finished, or while something is installing, **Connect setup token** and **Connect organization accounts** are disabled.

> [!NOTE]
> [Organization] On a Mac that has been turned into a shared PC (macOS 13 or later, installed in the Applications folder), when the owner connects ChatGPT or Claude, **Set up personal AI protection** comes first. That account is used only for personal conversations the owner starts on this Mac, and team work runs under a separate macOS account. It needs a macOS administrator's approval, and after connecting you choose it from the AI account menu in the Chat composer ([17.1](#171-machines)).

The **AI shown in chat** switches, which hide AIs you do not use from the selection list, have moved to **My settings** → **General** → **AI Tools** ([7.3](#73-set-the-ai-list-and-defaults)).

### 2.3 Reopen it later

**Option ① The progress row in the sidebar**: If Getting started is not finished, a progress ring and a **Getting started** N/2 row (N/3 for an organization) appear at the very bottom of the list sidebar. The progress counts only the required setup. Click it to open Getting started in My settings and continue with the remaining steps. When you hover over the row, a **×** (**Hide from sidebar**) appears on the right so you can hide it, and the row disappears by itself once you finish every step.

**Option ② Open it from settings**

1. Click the **profile button** at the bottom of the icon rail on the left.
2. Open **My settings** → **General** → **Getting started**.
3. If there are required tools left to install, click **Run automatically from this step**. If all the required tools are ready (`Required 2/2`), just check the status and close it with **Finish**. Clicking **Finish** also removes the Getting started row from the sidebar.

> [!TIP]
> On Windows, required tools such as Node.js and Git are installed for you automatically. If automatic installation is difficult, choose **I'll install them myself**. If checking that a tool runs times out, allow Saycode's tools to run in the alert from your security software (such as V3), then click **Try again**. If an error appears, click **Error details** → **Next steps** → **Installation guide**, and if you need to, copy the log with **Copy log** and send it to your support contact.

> [!TIP]
> On macOS, Saycode downloads and installs Git by itself even without the Xcode Command Line Tools. If the download fails, the Git row shows **Installation failed**; check the error details and then click **Try again**.

> [!TIP]
> You can manage AI accounts later in **My settings** → **General** → **AI Tools** with **Connect**, and with the **…** menu on a row → **Disconnect** / **Add account** and so on ([7.3](#73-set-the-ai-list-and-defaults)).

---
## 3. A tour of the screen

**Saycode starts from the icon rail and the conversation list on the left, and you open settings from the profile button at the bottom left.** This chapter introduces the main landmarks on screen. It also introduces the bottom bar at the very bottom of the window ([3.5](#35-bottom-bar)) and the Dashboard and My Documents, which only some organizations see ([3.6](#36-dashboard-and-my-documents)).

### 3.1 The sidebar

<img src="assets/en/sidebar-crop.png" alt="The sidebar (Project tab, v0.1.91 screen) — the Chat, Project, Work board, Schedules and Integrations (now Integrations/Extensions) menus, the Chat/Project tabs and the new project button, the project list with its conversations, and the profile and bell icons at the bottom. The menus have since moved to the icon rail on the left, and New chat and New project rows sit above the list" width="280" />

Since v0.1.118, the left side of the screen is split into three parts: the vertical **icon rail** at the far left (the column of menu icons), the **list sidebar** next to it (the organization and conversation list), and the rounded main area where the conversation opens. The conversation tabs you have open sit in the **top bar** at the very top of the window ([10.2](#102-open-conversation-tabs)).

**Left side of the top bar**

| Location | Contents |
|---|---|
| **Sidebar button** next to the **saycode** text | Collapses and expands the list sidebar (⌘B). A small mark appears on the button when an update is waiting. |
| Magnifying glass (**Search conversations**) | Opens the search window (⌘K or ⌘⇧F), with the **All**, **Chat**, **Projects** and **Artifacts** filters → [10.8](#108-find--conversation-search-and-quick-open) |
| **Status button** | Shows a three-dot speech bubble when a conversation is waiting for input, or a spinning icon when conversations are only running (if neither, there is no button). Click it for the **Awaiting input** and **Running** conversation lists, with **Open work board** (⌘⇧A) at the very bottom. |
| Conversation tabs | The tabs of the conversations you have open follow. On the start screen, a terminal icon appears at the top right. |

**Icon rail** (from top to bottom)

| Icon | Contents |
|---|---|
| **Chat** | Opens the conversation list sidebar (**Chat** · **Project** tabs) → [Chapter 4](#4-work-without-a-project-in-chat), [Chapter 5](#5-create-a-project) |
| **Say Browser** [Developer] | The built-in browser the AI uses. It appears when you turn on **Show AI Browser shortcuts** → [9.5](#95-say-browser) |
| **Saybot** [Developer] | Appears when you turn on **Show Saybot (experimental)**. Click it to open the bot list in the list sidebar → [12.4](#124-saybot-experimental) |
| **Schedules** | The screen for handing work to the AI at set times. In Personal use, you see only an example and a **Login** button → [Chapter 13](#13-schedules) |
| **My Documents** [Signed in] | Visible only to some organizations → [3.6](#36-dashboard-and-my-documents) |
| **Integrations/Extensions** | Connect AI accounts and services and install extensions (old name "Integrations") → [Chapter 16](#16-integrationsextensions-and-messenger-channels) |
| **Work board** [Developer] | A kanban view of all conversations. Hidden by default → [Chapter 12](#12-work-board) |
| **Dashboard** [Organization] | Visible only to some organizations. The number next to the icon is how many things are waiting for your answer → [3.6](#36-dashboard-and-my-documents) |
| **Profile button** and **bell icon** at the very bottom | The profile button opens the [profile menu](#32-the-profile-menu) (in Personal use it appears as "Personal workspace · Guest", or the display name once you set one). The bell icon is **Recent notifications**, described below. |

**List sidebar** (when you click the **Chat** icon)

| Area | Contents |
|---|---|
| **Organization name** [Organization] | The organization image and name at the very top. If you belong to several organizations, a down arrow follows the name; click it and the list of organizations opens right below the name so you can switch. Owners and admins also see a shield-shaped **Organization admin** icon next to it. |
| **New chat** | Opens the Chat start screen each time you click it. It is shown on a gray background while you are looking at the Chat start screen → [Chapter 4](#4-work-without-a-project-in-chat) |
| **New project** | Opens the **New project** window right away → [5.2](#52-the-new-project-window) |
| **Chat / Project tabs** | Switch the list below between chats and projects. In [Multi-chat mode](#109-multi-chat-mode-and-split-view) only the list changes, and the conversation you were viewing and the tab row stay as they are; with Multi-chat mode off, the conversation you last viewed in that kind opens (or that kind's start screen if there is none). The filter button to the right of the tabs changes how the list is shown (see below). |
| Search box and list | Type in the search box just below the tabs (**Search chats** on the Chat tab, **Search projects** on the Project tab) and the list of the selected tab narrows right away; clear it with the clear button or Esc. Click a project to expand its conversation list (a project with no conversations opens a new-conversation composer right away), and use **More** to load more when there are further conversations. |
| **Getting started** row | Appears at the bottom of the list as **Getting started** N/2 (N/3 for an organization) only while setup is not finished ([2.3](#23-reopen-it-later)). |

**Conversation row marks**: The status shows as an icon on the title row, and the status name (such as `waiting for your input`) and how long it has waited appear when you hover. The conversation you have open has a bold title on a light background. A conversation waiting for your answer gets an orange **Awaiting** badge after its title (it disappears once you send or skip the answer), and a red diamond dot means it ended in failure and you have not opened it yet. When a conversation has a status dot, the dot appears in place of the worktree icon (green, blue, red or gray depending on the linked PR’s status); once you check the conversation, the worktree icon comes back. The PR number is shown at the right of the row, and hovering over a project conversation shows the folder, branch and PR number. Hover over a row and an **Archive** icon (and a pin) appears; right-click a row for the full menu, with **Archive**, **Pin conversation** and more ([Chapter 10](#10-manage-conversations)).

**List search and view**: The magnifying glass in the top bar (⌘K) searches chats, projects and artifacts all at once ([10.8](#108-find--conversation-search-and-quick-open)). The filter button on the Project tab (**Project view options**) lets you pick the scope **All / My projects / Collaborating / Shared with me**, **Sort conversations** (with **By status**, conversations waiting for your input move to the top), and a **Conversation status** filter. Click **Default view** to return to the original view.

**Recent notifications (the bell icon)**: Clicking a notification takes you to that conversation, and **View all** opens the notification center (**Unread / Read** tabs). [Signed in] It shows the same notifications as the web and mobile apps, and read and deleted states stay in sync across devices (**Clear all** also clears the notifications on other devices). While an update downloads, a progress ring fills to the left of the bell; click it to reopen the update card (the **Update** button in the bottom bar does the same).

**Collapse and width**: Collapse and expand the list sidebar with **⌘B** (or the sidebar button in the top bar). Even when it is collapsed, the **icon rail** stays; hover over the Chat, Saybot or Schedules icon and the list floats briefly over the main area so you can pick from it right away (it closes with Esc or a click outside). At the bottom of the rail are the notification bell and the profile avatar, and you open My settings by clicking the avatar and using the profile menu. When expanded, drag the right edge of the list to change the width. When the window is narrow, the list and the main area take turns on screen.

<img src="assets/en/sidebar-collapsed.png" alt="The collapsed sidebar (v0.1.91 screen) — the icon bar, with the notification bell and the profile avatar at the very bottom. Today this column is the icon rail, which is always visible even when the list is expanded" width="64" />

> [!TIP]
> Hover over a project row and use the three-dot (⋮) menu to choose **Pin**, **Project settings**, **All chats** and **Add folder** ([8.2](#82-the-files-tab)). The conversation row menu is covered in [Chapter 10](#10-manage-conversations).

### 3.2 The profile menu

Click the **profile button** at the bottom of the icon rail on the left to open it. The order below is for Personal use.

<img src="assets/en/profile-menu-crop.png" alt="Profile menu (Personal use, v0.1.91 screen) — Select organization, Select machine, Login, New window, My settings, Developer mode (now Multi-chat mode), Developer feature settings, Dark mode, the language row, Ask on KakaoTalk, End personal use" />

| Item | Description |
|---|---|
| **Select organization** | Switch the organization you work in. In Personal use it shows "Personal workspace", and if your account belongs to several organizations, choose from the list. [Organization] An organization you cannot enter right now because of IP access restriction is marked **Restricted**. |
| **Select machine** | Choose the default machine for running new work. The list is split into **Machines I registered** and **Other machines** (**Shared machines** if they are all shared), and the current PC is marked with a check at the top of its group. Offline PCs registered by other people do not appear. Rename a machine with the pencil that appears when you hover over its row (clear the name and save to restore the original). If this computer is not connected, a notice and **Check again** appear below the list. The machine name in the bottom bar → **Change machine** makes the same choice ([3.5](#35-bottom-bar)). When there is a CLI update notice for a machine, [Organization] an **UPDATE** button appears to the right of **Shared machines** and opens the CLI update list window (**Hide for a day** in that window hides it for a day). |
| **Login** | Sign in to an account. A signed-in account shows **Log out** instead. |
| **New window** | Opens one more app window (⌘N). |
| **My settings** | All settings (⌘,). Explained in [3.3](#33-general-and-develop-in-my-settings). |
| **Multi-chat mode** | When on (the default), conversations open in several tabs and you can split the screen like an IDE; when off, only one conversation is shown. Tabs you already opened are not removed when you turn it off → [10.9](#109-multi-chat-mode-and-split-view). It is different from **Developer feature settings** below. |
| **Developer feature settings** | A set of switches for hidden features → [3.4](#34-developer-feature-settings) |
| **Dark mode** | A switch that turns the dark theme on and off. |
| Language row | It shows the name of the current language. Click it to choose from **한국어**, **English**, **日本語** and **简体中文**; the change applies immediately and is kept. |
| **Ask on KakaoTalk** | Opens an open chat room. When you are signed in, it becomes **Contact support** (you can attach up to 3 images). |
| **End personal use** | The very bottom item, shown only during Personal use ([1.3](#13-option-①-personal-use--start-without-an-account)). |
| **Organization admin** [Organization] | Visible only to organization owners and admins (at the very top of the menu when shown, with a shield-shaped icon). The same icon next to the organization name at the top of the list sidebar opens it too. You verify with your password once more, then the admin window opens → [Chapter 18](#18-teams-and-organizations) |
| **Check for updates** | Visible in official installs. When a new version is available it becomes **Download update** / **Restart to update**; clicking it closes the menu, and the update card at the bottom of the screen shows the progress ([20.2](#202-update-the-app)). |

### 3.3 General and Develop in My settings

When you open profile menu → **My settings** (⌘,), you switch between two areas at the top left: **General** and **Develop**. The left menu of General is divided into the groups **Account / Security / Preferences / AI / Desktop app**, and Develop into the groups **Development environment / Development tools**. **About Saycode** (app version and update check) is pinned at the very bottom of the left menu.

The **Security** group gathers **Security**, **Two-step security**, **Browser approval**, **Login vault** and **Recovery key**. Most of them are [Signed in] features, and only some appear in Personal use ([14.6](#146-global-pause-and-organization-policy), [14.7](#147-login-vault), [14.8](#148-two-step-security-recovery-key-and-browser-approval)). The **AI** group has menus such as AI tools, System Prompt and conversation search, along with **Browser control** (desktop app only, [Signed in]), which connects the Chrome you normally use ([16.4](#164-control-the-computer-and-browser)).

Type what you are looking for into **Search settings** at the top left, such as `dark mode`, `sound`, `pause`, `automatic work` or `vault`, and only the matching menus are shown (old names work too, for example `checklist` finds **Getting started**). If the menu you were viewing is not in the results, the first result opens automatically.

<img src="assets/en/settings-search-alias.png" alt="My settings — typing machine in Search settings leaves only the Machines menu under Develop, Development environment, and it opens automatically" />

A full map of the menus is in [Appendix B.1 and B.2](#appendix-b-menu-and-settings-map).

> [!NOTE]
> Menus marked [Signed in] do not appear in Personal use (for example **Skills** and **Connectors**). Also, settings that an organization admin turns off are locked and carry the notice "Set by your organization policy, so you cannot change it."

### 3.4 Developer feature settings

Click profile menu → **Developer feature settings** (or **My settings** → **Develop** → **Developer feature settings**, desktop app only) and turn on the switches below. Only **Show bottom bar** is on by default; the rest are off by default.

<img src="assets/en/dev-features-toggle-on.png" alt="Developer feature settings (v0.1.91 screen) — Show CPU & memory and Show Work board menu are on. Show bottom bar, Show Saybot (experimental), Show AI Browser shortcuts, Conversation ownership verification (experimental) and Conversation ownership relay (experimental) have since been added" />

| Switch | When on |
|---|---|
| **Show bottom bar** | On by default. Shows the line at the very bottom of the window (machine, how much AI you have left, the app version and updates). When you turn it off, the line disappears and the machine connection status appears in small text under the composer ([3.5](#35-bottom-bar)) |
| **Show CPU & memory** | Shows the machine's CPU and free memory at the right of the bottom bar (under the composer if you turn the bottom bar off) |
| **Show machine details** | Shows details when you hover over an item in the machine picker |
| **Show Work board menu** | Adds the **Work board** menu to the icon rail. You can still open it with a shortcut or the status button in the top bar when it is hidden ([Chapter 12](#12-work-board)) |
| **Show Saybot (experimental)** | Adds **Saybot** to the icon rail. This is different from messenger bots, and bot folders and conversations remain even when you turn it off ([12.4](#124-saybot-experimental)) |
| **Show AI Browser shortcuts** | Adds **Say Browser** to the icon rail ([9.5](#95-say-browser)) |
| **Show conversation summary menu item** | Adds **Show conversation summary** to the project conversation ⋮ menu ([10.1](#101-conversation-summary-and-the-message-rail)) |
| **Show tool icon sidebar** | Shows a column of file, terminal, browser, changes and preview icons on the right of the project conversation (not shown in Chat conversations) |
| **Show tool results** | Shows the output or error a tool returned inside an expanded tool card (secrets are hidden) |
| **Use standalone mode alongside your account** | Use this computer's **Personal use** alongside your signed-in account. The profile menu gains **Switch to local-only mode**, and **Back to account** to return. (On a PC where you have signed in to an organization account with IP access restriction, **Switch to local-only mode** is hidden.) |
| **Show computer and browser control settings** | Adds a **Computer & browser control** item to the AI group in My settings (still being tested, for checking macOS permissions) ([16.4](#164-control-the-computer-and-browser)) |
| **Show all-PC usage** | Shows a summary of usage by account across all PCs in the AI usage window. An AI checked on another PC also opens from its own button in the bottom bar ([7.4](#74-the-ai-usage-window)) |
| **Show OpenCode free-model start** | Shows the free-model install and start item in the model menu (right below ChatGPT and Claude) ([7.5](#75-start-with-free-models-opencode)) |
| **Conversation ownership verification (experimental)** | Verifies ownership of new conversations on compatible machines. The machine's Saycode runtime must be `1.1.10-aplus.451` or later with ownership verification set up; otherwise the conversation is created as a normal one. |
| **Conversation ownership relay (experimental)** | On compatible machines, lets the AI recognize other conversations you opened as yours (on places like a shared company PC, where the account alone cannot tell it is the same person). It applies only to conversations created with **Conversation ownership verification (experimental)**, so turn them on together. It takes effect as soon as you turn it on or off. |

> [!NOTE]
> **Organization search settings** [Organization] is not in this list in Personal use. In Personal use, the browser and preview panels inside the app do not appear either ([Chapter 9](#9-see-it-fix-it)). A switch whose value your organization policy has fixed appears locked.

### 3.5 Bottom bar

**The single line at the very bottom of the window. It shows the machine you are using, how much AI you have left, and the app version and updates, all outside the composer.** It is on by default; turn it on and off with **Developer feature settings → Show bottom bar** ([3.4](#34-developer-feature-settings)). When you turn it off, the line disappears and the work area grows downward, and the machine connection status appears in small text under the composer.

| Location | Name | What it does |
|---|---|---|
| Left | **Machine** name | Shows a computer icon, the name and the connection status. This computer carries a green **This computer** badge. Click it to see the name, status, operating system and CLI version, with **Change machine** below (or **Register this computer** if you have not registered this computer yet). |
| Right of the machine | **AI remaining usage** | How much is left for each AI, such as Claude and ChatGPT (a bar and a number). Hover to see the limit period; click to open the AI accounts and limit details ([7.4](#74-the-ai-usage-window)). The AI selected now has a light background, and an AI that is responding glows softly. A notice appears on accounts whose usage is out of date or that need to sign in again. |
| Next | **saycode plan** [Signed in] | If your organization has the saycode plan, the remaining amount is shown; click it to see this month's usage and the reset date ([7.6](#76-saycode-plan-and-internal-ai)). |
| Next | **+** (**Add AI connection**) | Starts a **ChatGPT**, **Claude** or **OpenCode** connection. If your organization does not have the saycode plan yet, **Use saycode plan** also appears (a plan inquiry, or the web payment screen if payment is needed), and **AI Tools** at the bottom jumps to AI Tools in My settings. |
| Right | **CPU & memory** | Shows the machine's CPU and free memory when [Developer] **Show CPU & memory** is on. |
| Right | **Update** | Appears only when an update is waiting. Click it to reopen the update card, where you check the download, progress and restart ([20.2](#202-update-the-app)). |
| Right | **Update CLI** | Shown to owners and admins of some organizations when a CLI update notice exists for a machine. Click it to open the CLI update window. |
| Far right | App version | Shown like `v0.1.120`. Click it to see the app, Electron and Chrome versions. |

**Change the machine**: Click the **Machine** name → **Change machine** and the **Choose a machine** window opens as a grid of cards. Compare machine names, operating systems and whether it is this computer on the cards, and move with the arrow keys and press Enter to choose. The machine you pick here is the same **default machine for new work** as **Select machine** in the profile menu ([3.2](#32-the-profile-menu)). The machine of a project or conversation you already started does not change here.

> [!TIP]
> There is also a bar showing how much of the selected AI is left on the left side of the row under the composer, right after the **⋯** button ([6.3](#63-what-to-know-about-the-composer-first)).

### 3.6 Dashboard and My Documents

**Two menus on the icon rail — only some organizations see them.** If you do not see them, you can skip this section. They do not appear in Personal use.

#### Dashboard [Organization]

**This is where you see what needs your answer and what your team is up to, on one screen.** Click the **Dashboard** icon on the rail to open it; the number next to the icon is how many questions and approvals are waiting for you. The Dashboard has a sidebar of its own.

| Sidebar | Contents |
|---|---|
| **Today** | The first screen. **My activity**, **Our teams** (click a team card to see that team's relationship map), a **Relationship map** of the organization's members (**Whole team** / **Centered on me**), and **Organization updates** appear in turn. |
| **Me** → **My to-dos** | Questions, approvals, results you have not checked yet and PRs that passed CI are gathered with the longest-waiting first. They are split into **Waiting on you** (questions and approvals) and **To review** (finished results and PRs), and you handle each right away with the button on the row (**Answer** · **Open approval** · **See result** · **Open PR**). When you finish everything, you see "All caught up". Conversations to pick up again (**Continue working**) and work running at the same time (**Parallel work**) are here too. |
| **Me** → **AI work coaching** | Based on recent activity on this computer (the last 7 days, and the last 4 weeks for focus time), it shows **To improve / Worth trying / Going well** with the numbers behind them. Click **Talk with an AI coach** and an activity summary is filled into the Chat start screen composer; check it and send it yourself. It appears after about 3 days of records. The calculation happens only on this computer, is not sent to the server and cannot be seen by admins (**Only you can see this**). |
| **Me** → **AI token usage** | Visible when you have permission. See token usage by project and by model, switching the period. In organizations that show this menu, it replaces the **Token usage** menu in My settings. |
| **Teams** · **My teams** | Choose a team you belong to and see its updates. |
| **Recent members** | People you looked at recently and teammates you worked with. Click a name and **Member information** attaches on the right, so you can keep using the main area while you see your connection to that person (same team, same project, shared results). Close it with the close button or Esc. |

#### My Documents [Signed in]

**This is where you gather the documents you saved or that were shared with you.** Click **My Documents** on the rail and its own sidebar opens, where you choose between **My library** and **Shared with me**. You can **Search documents** next to the title, and click the title of a document under **Recently viewed** to reopen its preview. You can preview PDFs and Office documents converted to PDF, and links to documents on the same server inside Markdown open right away (other web links open in your default browser after you check the address). Use **More (…)** → **Add to My Documents** on a result file card to put a file the AI made here ([4.3](#43-view-save-and-share-result-files)). You can also drag files in to upload them. If your organization's security policy blocks documents, this menu is not shown.

---
## 4. Work without a project in Chat

**This is where you ask questions right away, without creating a project, and create documents, tables and presentations.** Conversations are saved and can be continued even in Personal use.

> [!NOTE]
> **Requirements**: To start a conversation you need **one online machine** and **one connected AI**. If either is missing, "Open machine settings" or a **Connect my AI account** button appears under the composer ([Chapter 2](#2-getting-started)). Until you are ready the composer looks disabled, but what you have typed is kept.

### 4.1 Send your first question

<img src="assets/en/home-chat.png" alt="Chat start screen (v0.1.91 screen) — Hello, Guest and What can I help you with? above the composer, five starter cards under it, and a terminal icon at the top right. It now has the Chat · Project · Develop tabs at the top and a project chip under the composer, and the machine name has moved to the bottom bar" />

1. Click **Chat** on the icon rail on the left (or **New chat** above the list), or choose **Chat** from the rounded tabs **Chat · Project · Develop** at the top of the start screen. The tab you chose last is remembered for the next start screen.
2. Type your request in the center composer (the greeting and `What can I help you with?` appear on one line).
3. Send it with the **send button** (paper airplane) on the right of the composer, or with Enter. The microphone (voice input) is just to the left of the send button; when the composer is too narrow and it folds away, use **⋯** → **Voice input**. In the row under the composer, the model button is at the right, and the AI remaining-usage bar is on the left, next to **⋯** ([6.3](#63-what-to-know-about-the-composer-first)). To send with ⌘Enter instead of Enter, go to **My settings** → **Shortcuts** → **Send message with** and choose **⌘Enter sends** (Enter then adds a new line).
4. When the conversation opens, it is added to the list in the sidebar's **Chat tab**, and you can keep asking in the same screen.

To change the machine that runs a new Chat, click the **machine name** on the left of the bottom bar at the very bottom of the screen and choose a card under **Change machine** (only online machines appear) ([3.5](#35-bottom-bar)). The machine of a conversation you already started does not change here. If you turned the bottom bar off, click the machine name under the composer instead. The **terminal icon** at the top right of the screen opens the [bottom terminal](#87-bottom-terminal) without leaving Chat.

**Project chip**: Choose a project in the **Choose project** chip below the composer and the screen switches to the **Project** tab with your text kept as it is; when you send, a new conversation starts in that project. You can search for projects or create a **New project** from the chip, and removing the project takes you back to Chat. Your text and attachments follow you when you switch between the Chat and Project tabs.

> [!TIP]
> Click a **starter card** under the composer (**Make a PDF · Build slides · Write & edit docs · Review a document · Research**) and an example request is filled in.

### 4.2 Create documents and work folders

For Office documents such as DOCX, XLSX, PPTX and PDF, **type the format and content directly in the composer**. Example: *"Create a Q3 equipment rental status report as a DOCX."* The Document, Spreadsheet, Presentation and PDF document items that used to be in the composer's **+** menu, and the template gallery, have been hidden for now since v0.1.97.

- For documents the AI creates, it also leaves how they were made in `documents/.sources/`, so in the next conversation you can fix only the part you need, such as "just fix the table" (the same goes for project conversations). If you do not want this, turn off **Document work guide** in **My settings** → **General** → **System Prompt** → **Default instruction details**.
- Attach reference files with **+** → **Add files or photos** (⌘U) or **Add folder**.

**Choose work folder** — To chat in an existing folder on this computer (or another machine), click **+** → **Choose work folder**.

1. A window with a **Work folder** field opens. Click **Add** and Finder (File Explorer on Windows) opens for this computer, or a folder browser window for another machine.
2. If you click the machine name in the window to change it, the machine of the Chat composer changes along with it.
3. If you choose a folder outside your home folder, an **Allow access to this folder?** confirmation opens right away. If you cancel in that window, the folder row shows **Needs access**, and you allow it later with **Allow this folder** on the row ([5.2](#52-the-new-project-window)).
4. Click **Select** and the Chat starts in that folder.

### 4.3 View, save and share result files

Files the AI creates appear as **file cards** inside the answer. One row on each card has the **file name**, **Save** and **Public link**.

<img src="assets/en/result-file-card.png" alt="Result file card — file name, Save and Public link" width="520" />

1. Click the **file name** and the document opens in the right-hand workspace tools panel (DOCX, PDF, HTML, Markdown and images are supported). HTML results show an inline preview in the chat first, and right after the first HTML result is created, a file tab sometimes opens in the right panel on its own. Click **Open in panel** (to the left of **Save**) on the row below the preview and the same document opens as a file tab in the right panel, so you can view it next to the conversation (if it is already open, that tab comes to the front). PPT, Word and Excel files encrypted by company security software (DRM) are shown through the HTML preview the AI left alongside them, with a note that it is a "preview for secure environments". The right-hand file panel in Chat gets a tab per file each time you open one (close it with the tab's X), and when you first open it, it lists the files created in this conversation, newest first (a **Search file names** box appears with 10 or more). If no file has been created yet, an illustration appears, and the full work folder list starts collapsed and opens with the folder button at the top right.

   <img src="assets/en/chat-result-html-panel.png" alt="HTML report result — the inline preview and file card in the conversation on the left, and the report opened in the right-hand panel" />

2. Click **Save** to save it to a location of your choice on your computer.
3. **Public link** is shown on the card even if you have not signed in, but creating and publishing a link requires a [Signed in] account. In Personal use, clicking it opens the Public link extension install notice, and the extension is installed only after you click **Install**. For a signed-in account, this extension is installed automatically at the first sign-in. If the file is not in this work folder (a file created on another PC or in another work folder), a "This document or file cannot be used for a public link" notice opens instead of the settings window, and once you close it, the **Public link** button for that file disappears. Publish such a file from the conversation in the work folder where it lives. If you only have view permission in a shared project, the button is not shown. To publish:
   1. Choose **Who can open**. The default is **Anyone with the link**; if you choose **Organization only**, organization members must sign in to open it.
   2. Choose **Expires** from 1 day, 3 days, 7 days or 30 days.
   3. Click **Publish** and an address is created. Copy it with **Copy link**.
   4. After you publish, the button turns into a check icon. Click it again to see the current address, access setting and expiry, along with **Copy link** and **Stop publishing**. If the file is edited after you published it, you see "The file changed after it was published." and the **Publish revised file** button turns green. A link you already sent keeps showing the content as of when you published it, so to share the latest content, create a new address with **Publish revised file** and send that (the old link stays, so click **Stop publishing** if you need to). The HTML you can publish is up to 20MB (when the server supports it).
4. [Signed in] On the card of a signed-in account, **More (…)** → **Add to My Documents** is also available. Cards in Personal use do not have this button.

**File status marks**: If a file that was given only by name cannot be found in the work folder, the card shows **File missing**. If files with the same relative path exist in several places, Saycode does not pick one at random; it shows **File selection required** and a **Choose file** button. A document saved in the project folder (or in another folder opened with it) opens and saves as it is when it has the same relative path.

**Recent results**: Click the **Recent results** button in the personal Chat header to see the files created in this Chat gathered together. Each row has **Save** and a more menu to the right of the file name, and opening the saved copy or showing it in its folder are inside the more menu.

**Zoom an HTML result**: Hover over the inline preview and **− 100% +** appears at the top right. Adjust it from 25% to 300%, and click the zoom number to return to 100%. The size of the whole app does not change.

> [!IMPORTANT]
> **Creating a public link works with a signed-in account.** In Personal use, use **Save** and viewing inside the app. You cannot click Public link while the AI is answering.

### 4.4 Input features available in Chat

Most of the same features as in project conversations are available in the Chat composer. See [Chapter 6](#6-project-conversations-and-the-composer) for details.

- **+**: **Add files or photos** (⌘U), **Add folder**, **Choose work folder**
- **⋯** (**Additional conversation options**) under the composer. It has **My prompts** and **Search prompts**, and once the conversation has started, **Plan mode** is added. When the composer is too narrow and the microphone folds away, **Voice input** goes into this menu too.
- While the AI answers, you can put your next request in the **queue**, and you answer the AI's questions with the **question form**.
- **Plan mode**: After the conversation has started, turn on **⋯** → **Plan mode** and send, and the AI shows you a plan before it creates files ([Chapter 6](#69-plan-mode--get-a-plan-first-then-start-work)).
- `/btw` (side question), `/recap` (summary), `/usage` (AI usage), `#ego-browser` ([6.4](#64-composer-menus-and-special-input)), rendering of code blocks, tables and `[!NOTE]` callouts, and pasted-text cards for long pastes
- Find words within the Chat with **⌘F** (the same as right-click in the body → **Find in conversation**).
- [Signed in] You can create a **schedule** by just saying so, for example "Summarize this every day at 9 a.m." ([Chapter 13](#13-schedules)).

> [!TIP]
> When you wonder how to use something, ask in Chat, for example *"Where do I turn on dark mode?"* The Saycode AI answers with in-app guidance and opens the matching settings screen right away. You can turn this off with the **Saycode usage guide** switch under **My settings** → **General** → **System Prompt**.

### 4.5 Move a Chat conversation into a project

Use this when you want to carry on in a project the work you started in Chat. **In Personal use, the Chat conversation's more menu (⋮) does not have this item**. Instead, **Continue with an AI tool** in the Chat ⋮ menu lets you carry on in a new Chat with a different AI and model ([10.7](#107-continue-and-branch)). With a [Signed in] account, move it into a project as follows.

1. Click **Conversation options** in the Chat conversation header and choose **Convert to project**.
2. Type the **New project name**. If the conversation has files to move, tick the files to bring along under **Files to move** (use the small refresh icon, tooltip "Refresh file list", to read the list again). A conversation with no files to move does not show this field, and it converts without files.
3. Click **Convert** (it shows "Converting…" while it works) and a new project conversation opens, and you can keep writing in its composer right away.

> [!NOTE]
> The new project is first created as private to you; to share it with others, do it in the project settings. Close the window with the X at the top right.

---
## 5. Create a project

**Connect your folder or repository as a project, and you can build and edit code in many conversations inside it.** In one window, you choose among a new folder, an existing folder, a Git repository and a ZIP file.

> [!NOTE]
> **Requirements**: You need an **online machine** to create the project on. The **Git repository** tab requires a [Signed in] GitHub or GitLab connection (**My settings** → **Develop** → **Repositories**); the other methods work without an account.

### 5.1 The Project and Develop tabs on the start screen

Of the tabs **Chat · Project · Develop** at the top of the start screen, **Project** and **Develop** are where you start with a project (the former Build tab is now the **Project** tab).

| Tab | When to use it |
|---|---|
| **Project** | Type what you want done in the composer and send. If you choose an existing project with the **Choose project** chip below the composer, a new conversation starts in that project's **original folder** (even if you turned on a worktree in another conversation). When you send, a new tab opens right away and the chat start status appears under the first message; if it cannot start, click **Try again** in that tab. |
| **Build** (a toggle in the Project tab) | Describe what you want to build **in words** and start a new project from planning. Turn on the to-do list icon (**Build**) to the left of the microphone in the composer and the hint changes to `Start your project with a plan`; when you send, a plan appears, and when you approve it, the work moves on to building ([6.9](#69-plan-mode--get-a-plan-first-then-start-work)). It opens turned on when you come in through **Project** in the sidebar, and turned off when you switch tabs on the start screen. It cannot be used while an existing project is chosen. If you turn Build off and send without a project, a new project is created and starts as a work-mode conversation. |
| **Develop** | For developers who start from a code repository or folder. It has three cards, **Create a project** · **Import code repository** · **Import ZIP/files**, and the recent projects list (connect a folder that already exists with **Work folders → Add** in [5.2](#52-the-new-project-window)). Open a conversation right away with the **New chat** button on the right of a project row; if conversations are waiting for an answer, a count such as `Awaiting input 2` appears next to the name. |

<img src="assets/en/home-develop.png" alt="Develop (v0.1.91 screen) — the Create a project, Import code repository, Import ZIP/files and Use a machine folder cards and the Recent projects list. Today there are three cards, and the Use a machine folder card is gone" />

<img src="assets/en/home-build.png" alt="Build (v0.1.91 screen; today, the Project tab with Build turned on) — the Start your project with a plan heading, the composer asking What would you like to build?, and the Recent projects card" />

Click the **machine name** on the left of the bottom bar → **Change machine** to choose which machine to start on ([3.5](#35-bottom-bar)).

When a project card or row shows **Running ports**, only the first port is shown, and you pick the others from the small window of the **+N** button. The Run tab of the project settings still shows every port.

### 5.2 The New project window

1. Click **Develop** tab on the start screen → **Create a project** and a window titled **New project** opens (this guide calls it "the New project window"). You can also open it from the other cards in Develop, with **Choose project › New project** in the project chip on the start screen, or with **New project** above the sidebar list (when you create it from the chip, the new project is chosen in the chip right away).
2. Choose a method with the tabs at the top of the window. The values you entered are kept when you switch tabs.

   | Tab | Description |
   |---|---|
   | **New project** | Just type a **Project name** and a new folder with that name is created on the machine (the name is tidied into lowercase letters and `-`; Korean characters stay as they are). To create it from an existing folder, click **Add** in **Work folders**. |
   | **Git repository** | Clone from a remote repository address onto the machine. |
   | **SVN import** | A tab that appears only when `svn` is installed on the selected machine. Enter the **SVN repository URL** (`https://`, `http://`, `svn://`, `svn+ssh://` or `file:///`), the optional **Username** and **Password** (leave them empty to use saved credentials) and the **Project name**, then click **Import project** and it downloads the repository and connects it as a project. |
   | **ZIP or files** | Create a project from a compressed file or from files. |

3. Click **Work folders** → **Add** and Finder (File Explorer on Windows) opens for this computer, or a folder browser window for another machine. If you choose several folders, the first becomes the work folder and the rest become additional folders (the former **Existing folder** tab has been merged into this feature).
4. Click the **machine name** in the Work folders field to change the machine the project is created on.
5. Check the name and click **Create project** (**Import project** for the import methods). As soon as the project is created, the new conversation screen of that project opens.

<img src="assets/en/create-project-modal-new.png" alt="The New project tab of the New project window (v0.1.91 screen) — Project name, Location and the Machine: This computer selection. It now has the Work folders field and the Add button" />

#### Open a folder outside your home folder

If you choose a folder outside your home folder with **Add**, an **Allow access to this folder?** confirmation opens right away. If you cancel in that window, the folder row shows **Needs access**, and you can create the project after allowing it later with **Allow this folder** on the row. You can allow folders only when you are using the app on this PC.

To add or cancel paths yourself, go to **My settings** → **Develop** → **Machines** → **Paths allowed on this PC**. Click **Add path**, choose **Choose folder…** or a drive and click **Allow**; to cancel, click **Revoke**.

> [!WARNING]
> If you allow a drive, your other devices signed in to the same account can reach that drive too, so allow only what you need. A folder on another PC can be allowed only in the app on that PC.

> [!TIP]
> If you are new, open a code folder you already use with **Work folders** → **Add** on the **New project** tab, or just type a name to start from an empty folder. Worktrees, branches and Commit & PR all work only for **Git repository projects**.

### 5.3 Project settings

With a project open, click the **Project settings** (gear) icon at the top left of the conversation (the project name appears when you hover over it), or use the sidebar project's ⋮ → **Project settings**. It is divided into two groups, **General** and **Develop**.

| Group | Items |
|---|---|
| **General** | **Project info** (name, description, **Starting AI mode**, **Starting panel**, tags, color), **Desktop settings** (notification sound), **Delete project**. [Signed in] **Code repository** is in this group too. |
| **Develop** | **Work PC**, **Run** (dev server command and port → **Save run settings**), **Environment variables**, **Developer information** |

**Starting AI mode** and **Starting panel** really apply to new conversations. When you open or close the right panel in a conversation, that choice is remembered, so in a project where you keep the panel collapsed, new conversations also open with it closed (the planning panel opens per conversation).

[Organization] In projects where the organization has turned it on, you register, prepare and remove the organization's other machines in the **Registered work PCs** card under **Develop** → **Work PC**. Each time you start or reopen a project conversation, the organization's **default load** environment variables are applied; if a name overlaps, the project settings value wins.

Signed-in organization projects have more items, such as **Work together**, **Share project** and **MCP Servers** ([Chapter 18](#18-teams-and-organizations)).

> [!NOTE]
> Many items can be changed only by the **project owner**. You can attach up to 10 **tags** and filter by tag in the sidebar.

---
## 6. Project conversations and the composer

**When you open a project and start a conversation, the center is the conversation and the right side is the workspace.** This chapter explains how to start a conversation and use the composer.

> [!NOTE]
> **Requirements**: You need an online machine and a connected AI (or a [free model](#22-connect-an-ai-account)).

### 6.1 Your first conversation — build an app with one sentence

1. In the sidebar, click the **pencil icon (new conversation)** next to the project name, or press **⌘T** while a project conversation is open. The new conversation screen shows *"What can I help you with?"* and the composer (`Type a message`). Click the project name in the new conversation's title to search for and switch to another project, or to **Create project**. If there is already an empty new-conversation tab that you have not sent yet, clicking **New chat** again does not add another tab; it shows that tab again (your draft and attachments stay). To open one more tab, press **⌘T**.
2. Type your request in the composer.

   > *"Build a landing page for a coffee subscription service. Use only HTML/CSS and include a hero, 3 pricing plans, and a testimonials section."*

3. Send it with the send button (the round one) or with Enter.
4. The AI creates the files. The chat start status appears under the first message (if it starts with a new worktree, a step card for creating the work folder comes first), and while it responds, the work rows are expanded and you see `Working... · 23s`. When it finishes, they collapse into one row, `Worked for 51s ›`, and finished tool runs and thinking collapse into one line listing their kinds and counts, such as file reads, file edits and command runs (click to expand).
5. The answer comes with a file name chip (`index.html` **Save** **Public link**), an HTML preview inside the conversation, and a [changed files card](#68-after-a-response). Click **Open in panel** on the row below the preview and the same document opens in the Files tab of the right-hand panel, so you can see it next to the conversation.
6. To see the whole file, click **Show tools** (⌘⇧B) at the top right of the screen to open the workspace, then click **Files** → `index.html`. An HTML file opens as a rendered page, and if you switch to **View source** you can edit the code ([8.2](#82-the-files-tab)).

<img src="assets/en/project-new-chat.png" alt="Project new conversation screen (v0.1.91 screen) — the row above the composer (main, Connect repository, the Work copy checkbox and the project root folder button), What can I help you with?, and the composer. Now the model button is at the lower right of the composer, and the AI remaining usage bar is at the left of the lower row, next to ⋯" />

<img src="assets/en/build-by-chat.gif" alt="One-sentence request → the answer with an HTML preview inside the conversation → Show tools → opening index.html in Files" />

> [!NOTE]
> The **Preview** tab, the in-app **Browser** panel, element annotation and the AI browser are still offered only to some organizations, so they do not appear in Personal use or on most accounts. The workspace does not open by itself either. → [8.5](#85-browser-and-preview) The **Say Browser**, where the AI does web tasks inside the app, is separate; you turn it on in Developer feature settings. → [9.5](#95-say-browser)

> [!TIP]
> If you need a dev server, include *"start the dev server"* in your request. Otherwise the AI may finish with a single HTML file.

### 6.2 Screen layout

<img src="assets/en/project-chat.png" alt="Project conversation screen (v0.1.91 screen) — the conversation tab, the header, the message rail on the right, the row above the composer (main, Connect repository, Work completion) and the row below. Now the conversation tabs are in the top bar at the very top of the window, the model button and the context icon are at the lower right of the composer, the AI remaining usage bar is at the left of the lower row next to ⋯, and CPU and memory are in the bottom bar at the very bottom of the screen" />

- **Conversation tab row**: Conversations open as tabs, and the tab row is in the top bar at the very top of the window (if the list sidebar is open, it starts at the right edge of the list). With many tabs, scroll sideways with the mouse wheel or pick one from **Show other conversation tabs**. **⌘T** opens a new conversation tab in this project, and **New chat**, **Overview** ([8.1](#81-open-it-and-add-panels)) and **Show tools** at the right end open a new conversation, the workspace overview and the workspace. Hover over a button in the tab row to see its current shortcut.
- **Header**: At the top left of the conversation you see only the **Project settings** (gear) icon, and the project name appears when you hover over it. **⋮** and the other buttons are on the right; these buttons float over the conversation, so when you scroll, messages continue behind them. **New chat** at the end of the tab row opens a new conversation of that project in a new tab in a project conversation, and the Chat start screen in Chat. The **Preview** button appears to the left of ⋮ only in projects that can use preview, and the **Deploy** button only in owned projects that meet the deployment conditions (neither appears in Personal use).
- **Right edge**: the message rail (dots). To open the conversation summary, turn on [Developer] **Show conversation summary menu item**, then click **⋮** → **Show conversation summary** ([Chapter 10](#101-conversation-summary-and-the-message-rail)).
- **Composer**: it has an upper row (branch, repository status, **Work completion**) and a lower row. The upper row **starts collapsed**, so click the **Repository** tab at the top right of the composer to expand it. Once expanded, it stays expanded on this device for the next conversation and after you reopen the app. If there is no repository, you see **Connect repository** (or **No repository connected** if you are not the owner), and clicking the repository status icon opens the code repository in project settings. The lower row has **+**, **⋯** and the **AI remaining usage bar** on the left, and the **context icon**, the **model button**, the microphone and the send button at the lower right. CPU, memory and the machine name are in the **bottom bar** at the very bottom of the screen ([3.5](#35-bottom-bar)).
- **Long conversations**: Project conversations open from the latest messages. Scroll up, and when you get near the top a loading mark appears and the older history is attached automatically above the place you were reading. You can also click the conversation body once and press the **Home** key to load it. If loading fails, a notice appears, so scroll up again or click **Reload conversation**. A personal Chat also opens from the latest 24 messages and attaches older messages as you scroll up; in a short conversation, or when you try again, **Load older messages** / **Show latest reply** appear.

**⋮** (Project tools) gathers the features of this conversation (**Search this conversation** (⌘F), **Pin conversation**, **Continue conversation** and more) and the project features (**Git actions**, **Automation**, **Open in editor…**, **Project memory** and more). Files, terminal and changes are not in the ⋮ menu; open them with **Add tool panel** in the workspace on the right ([Chapter 8](#8-the-workspace)).

### 6.3 What to know about the composer first

At first you only need to know these five things.

- **Model button** (the lower right of the lower row): Choose the AI, model and effort from one button. If you pick a model yourself, it shows the model name and, in gray, the effort, such as `Opus 5.5 High`. If you leave the model on **Auto**, it shows something like `Claude Code · Auto`, and the actual choice appears in the badge above the answer, such as `Auto · Sonnet 5.5 · medium`. A new conversation first selects the saycode plan if you can use it, and otherwise your connected AI account → [Chapter 7](#7-ai-models-effort-and-usage)
- **AI remaining usage** (left of the lower row, right after **⋯**): The remaining usage of the selected AI shows as a bar and a number. When you change the AI, the value changes with it (in a saycode plan conversation it shows the saycode plan's remaining amount). Click it to open the usage window → [7.4](#74-the-ai-usage-window). The circular icon to the left of the model button is the context usage of a Claude conversation (see below).
- The **Work copy** checkbox (right of the upper row — if the upper row is collapsed, click **Repository** to expand it): When on, you work in a **worktree** (a copy of the working folder) used only by this conversation. With the slider icon next to it, you choose **Mode**, **Base** and **Bring current changes**. [Organization] When the mode is create new, you can choose another machine registered to the project as the machine to **Run on** (it starts from the branch in the online repository, so commits and unsaved files that exist only on the default machine are left out). It can be changed only in a **new conversation that has not been sent yet**, and the choice from your previous conversation may still be set, so check it before sending.
- **Project root** (the folder button next to Work copy): Use it in a monorepo when you want to work from a subfolder. Click **Select this folder** in the **Choose folder** window and the AI reads that folder's `CLAUDE.md` and `.claude` settings from the start. Use the **X** next to the button to go back to the root.
- **Work completion** (far right of the upper row, after the conversation starts): Review, PR and archive → [Chapter 11](#11-work-completion)

When the composer gets narrow (you opened a side panel or made the window smaller), the lower row folds in this order so it stays on one line: **AI remaining usage bar → effort display → microphone button → model name**. Hover over or click the remaining usage or the model button to see the folded information, and when the microphone is folded, use **⋯** → **Voice input**.

#### Context — see the breakdown and compact the conversation

In a Claude conversation, after the first answer, a circular context icon appears to the left of the model button in the lower row of the composer (there is no number; how full it is shows the usage). Click it and the window below opens.

1. The **Context window N%** window lists the tokens used and the **Breakdown · estimated at the last response**, largest item first (a warning appears at 80% or more).
2. To reduce it, click **Compact conversation**. If there is something you want kept in the summary, type it in **Compact instructions** and click **Compact**. **Include preservation guidance** is on by default and asks the AI to keep the constraints you gave.
3. What you were typing in the composer stays as it is, and **Cancel** or Esc sends nothing.

<img src="assets/en/composer-context-popover.png" alt="The Context window — 6%, tokens used, Breakdown · estimated at the last response, and Compact conversation" />

When free space on the machine's home disk drops below 3 GB, a warning appears above the composer. Click **X** to hide it in every conversation and window for 24 hours.

> [!NOTE]
> It appears only in Claude conversations, and you cannot compact while the AI is responding or waiting for your answer to a question.

### 6.4 Composer menus and special input

The **+** (**Add files or photos** (⌘U), **Add folder**) and **⋯** menus and the items in the upper row of the composer are in [Appendix B.3 and B.4](#appendix-b-menu-and-settings-map). **⋯** (**Additional conversation options**) always has **My prompts** and **Search prompts** ([6.5](#65-my-prompts--save-frequent-requests)); a new conversation also has **File checkpoints**, **Parallel run** and more, and after the first message a Claude conversation adds **Plan mode**. In the composer you can also use these inputs.

- `@` + file name → find a file among all the project files and put it into your request.
- `@` → **Git changes**: attaches `@diff` (uncommitted changes), `@staged` (staged changes) or `@git:N` (the last N commits) as a diff. This works only in a Git repository.
- `@` + conversation title → attach another conversation from the same project so the AI reads it. [Developer] If you choose a bot from the **Saybot** group, the task is handed to that bot ([12.4](#124-saybot-experimental)).
- `$` + skill or plugin name → choose a Codex skill installed on the machine and attach it as a chip above the composer (Codex conversations, on a supported machine of your own, or when the dedicated machine assigned to you is the Mac you are using now; the machine must be updated to the latest version).
- `#` → choose **#ego-browser** from the list and an `ego-browser` chip is attached right away; when you send, it is passed on in the format that suits the chosen AI. It works in new Chat and Project conversations and in conversations in progress, and needs an Ego Lite connection. If you connected Aside, you can choose **#aside-browser** in the same way ([16.2](#162-install-extensions)).
- `/` → the command list (up and down + Enter/Tab). If you click a blue command in an answer, such as `/review`, it is only added to the composer and not sent automatically.
- `/btw question` (side question): a short answer appears as a card without stopping the work in progress. It works only in a **Claude conversation** that has already started.
- `/recap`: shows a card summarizing "so far" and "next step" (a **Claude conversation** with 3 or more of your messages).
- When you paste long text it becomes a `Pasted text · N lines` card, and you can right-click text in an answer to **Quote** it. Other ways to attach files are in [8.8](#88-attach-files-to-the-conversation).

<img src="assets/en/composer-at-git-mentions.png" alt="Typing @ in the composer — the Files list and the Git changes group (@diff, @staged, @git:1)" />

### 6.5 My prompts — save frequent requests

1. Type a sentence you use often in the composer.
2. Open **⋯** (**Additional conversation options**) in the composer and click **My prompts**.
3. Click **Save current message** to save it.
4. From then on, click the sentence in the same **⋯** → **My prompts** list to put it straight into the composer. Edit it with the pencil icon and delete it with the trash icon.

> [!NOTE]
> The bookmark icon button that used to sit next to the composer is gone; both on the start screen (Chat · Project) and in the composer after a conversation is open, **My prompts** has moved into the **⋯** menu. Your saved sentences and how you use them are the same.

> [!NOTE]
> [Signed in] They are encrypted and saved to your signed-in account and synced, so the same list appears on other PCs. In Personal use they are saved only on this device, and they stay even after you end Personal use. Saved sentences appear in every project. When the composer is empty, the **↑** key recalls only the requests sent in the *current conversation*, one after another.

### 6.6 The queue — stack your next requests while the AI answers

You can type your next request in the composer even while the AI is answering.

<img src="assets/en/composer-queue.png" alt="A queue card above the composer during a response — the drag handle, the request text, and the Steer now, Edit and Delete icons" />

1. While the AI answers, type a request in the composer and press Enter, and it is added to the queue. The queue holds **up to 3** requests and sends them one by one, oldest first, once the answer finishes.
2. To hand something to the current answer right away without stopping the response, click **Steer now** on the card (the send icon). With the default settings, ⌘Enter (Ctrl+Enter on Windows) does the same.
3. Edit a request in place with **Edit** (the pencil icon), and remove it with **Delete** (the trash icon).
4. When you **stop** a response, the queue is kept but **it is not sent automatically.** Click **Resume sending** (the play icon) on the **Stopped · queued requests won't be sent automatically** row to carry on.

**New message during a response**: At the top of **My settings** → **Shortcuts**, choose what happens to a message you send while the AI is answering: **Add to queue** (the default), **Steer now** or **Stop and send**.

### 6.7 Answer the AI's questions

When the AI asks a question with choices, **the composer turns into a question form.** In the sidebar, an orange **Awaiting** badge is attached after the title of that conversation row (it goes away when you send an answer or skip).

1. Click a choice or pick one with the **number keys (1–9)**. If you want to write your own, type it in the field.
2. If there are several questions, move on with **Previous question / Next question**, and click **Send** at the end. To move on without answering, click **Skip**.
3. To answer with a file or photo, click **+** to the left of the box where you write your own answer → **Add files or photos**.

> [!NOTE]
> If you leave a question unanswered, the AI is **waiting for your answer**, and the queue is not sent either. Even in a conversation where you turned on **Allow all in this chat** on a permission card, you still have to answer questions and approve plans yourself ([14.2](#142-handle-approval-cards)).

### 6.8 After a response

- **Next steps card**: At the end of the answer to a message sent from the desktop app, a **Next steps** card is attached. It shows a summary of "what is done and what is left" and suggested buttons, and the hint text in the composer changes to the suggested sentence too.
  - In a Git repository project, the buttons **Request commit / Create PR / Merge PR / Fix CI with AI / Address review / Ask to resolve conflicts / Self review / Archive as done** appear only when they can be done now (they do the same thing as [Work completion](#11-work-completion)).
  - When a decision is needed, one question and reply buttons appear, and clicking a reply button sends that sentence straight away as your message. If you have text in the composer or the AI is answering, the reply buttons are blocked and the reason is shown.
  - Buttons that take a while, such as **Merge PR** and **Fix CI with AI**, show their progress and result in the row below the card and stay locked until they finish.
  - When you send your next message, the card folds into one line, and **Show next steps** opens it again. If no button can be pressed, you see "No button applies right now. Answer in the message box."
  - The answer to a message sent from the mobile app or a messenger gets no card, and the summary and question stay in the body of the answer. The card appears once the Saycode CLI on the machine is updated to a version that supports this feature.
- **Task list**: In a Codex conversation, a **Task list** card is attached below the answer, showing each item as **Pending · In progress · Done** and the progress such as `2/5 done`.
- **When a response is cut off**: If it was cut off without you stopping it, **Continue** appears with the cause, and an answer that failed with an error gets **Try again**. For a temporary error, an automatic retry countdown appears. If you stop it yourself, only the notice "The run was stopped." remains, with no button, so send the same request again in the composer.
- **Changed files card**: Below an answer that edited files, a card like `2 changed files +86 −0` appears, together with the line counts for each file, and it stays after a reload or restart. Click **View turn changes** and the Diff tab opens at **By turn** · **This turn** ([8.3](#83-the-diff-tab)).
- **Child conversations** (sub-agents): **N child conversations** appears in **⋮**, where you can **Steer** or **Stop** them, and in a child conversation you go back with **Go to parent conversation**.
- **Each message** has **Continue from here** next to its copy icon. Click it to open a window where you choose the AI tool and model to take over and the range of conversation to pass on; click **Continue** and a new conversation starts with the conversation up to that message (you can also choose the same AI, and the original conversation stays, [10.7](#107-continue-and-branch)).
- **Hover over one of your messages** to see **Copy message**, **Rewrite from here** (creates a new conversation from the conversation up to just before that message; possible only in a conversation linked to the AI's history), and **Delete message**. In a conversation with file checkpoints on, Saycode also asks whether to roll the files back ([11.7](#117-file-checkpoints-and-commits)).
- **Hover over an AI answer** (a Claude project conversation, the last answer of a turn) and you can create a new branch up to that answer with **Branch from here** ([10.7](#107-continue-and-branch)).

<img src="assets/en/changed-files-card.png" alt="The 1 changed files card below an answer — View turn changes and the per-file line counts, with the Next steps card under it" />

### 6.9 Plan mode — get a plan first, then start work

**This mode makes the AI show you a plan before it changes any files.** You can use it in Claude conversations (project conversations and personal Chat).

1. After you send the first message, click **Plan mode** in the composer's **⋯** menu and a check mark appears. This item is not shown before the first request of a new conversation.
2. Type a request and send it. Before changing any file, the AI shows a **plan card**. While it waits for your approval, the tab shows an **Awaiting input** badge.
3. On the card, choose **After approval** (**Allow everything** (default) / **Auto-approve edits only**) and click **Start work**. The AI starts working, and Plan mode turns itself off.
4. If you do not like the plan, click **Request changes** or **Deny with a reason**. Meanwhile Plan mode stays on, so your next message also gets a plan first.

<img src="assets/en/composer-plan-mode-menu.png" alt="The composer ⋯ menu — a check mark on Plan mode, and Search prompts" width="480" />

<img src="assets/en/plan-mode-plan-card.png" alt="The plan card of a Plan mode answer — After approval (Allow everything, Auto-approve edits only), Start work, Request changes and Deny with a reason" />

> [!NOTE]
> When you reopen the app, Plan mode starts out off.

#### Start work from a plan

In a conversation where a plan was made first, such as a project started from a plan (started with **Build** turned on in the **Project** tab of the start screen), you start the implementation with **Start work** below the answer.

- **Start work** right below the most recent answer that reflects the plan starts the implementation without a confirmation window, and if it cannot start, Saycode shows the reason and a button to try again.
- When the implementation is done, Saycode runs the preview server. On an account that shows the **Preview** panel, it opens by itself the first time, and if it fails you see the error and **Approve one AI recovery**. On an account that does not show it, check the result in the file tools as in [6.1](#61-your-first-conversation--build-an-app-with-one-sentence). You stop the work with the stop button in the composer.

---
## 7. AI, models, effort and usage

**Decide which AI works and how deeply it thinks, and check the remaining usage of your AI accounts.** In most cases, leaving the model on **Auto** is fine.

> [!NOTE]
> **Requirements**: Only the AIs and models you can use appear in the list. In a new conversation you can change everything. In a conversation in progress you can change the model and effort while the AI is answering, and once the answer has finished you can also change the AI and the connection (saycode plan or AI account) ([7.1](#71-choose-the-ai-model-and-effort)). The model list changes with updates, so rely on the list you see in the app.

### 7.1 Choose the AI, model and effort

<img src="assets/en/composer-ai-menu.png" alt="The AI menu of a new project conversation (v0.1.91 screen) — Claude Code, Codex and Opencode with the Claude Code model list (Auto, Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5, Legacy models), Effort, AI profiles. The AI Auto at the top and the Connection tabs at the bottom of this picture are gone; now saycode plan, AI account and Internal AI models appear in one list under section headings" />

1. In a new conversation, click the **model button** (the button that shows the current model name and effort) at the lower right of the composer.
2. The menu is one list. Under small section headings, the models of **saycode plan** (when your organization offers a plan), **AI account** (the AIs you connected) and **Internal AI** (when one is assigned to you) appear in turn, and **when you choose a model, the connection that model belongs to is chosen with it** ([7.6](#76-saycode-plan-and-internal-ai)). An AI account you have not connected yet is connected with **Connect** in the same list. To choose yourself, hover over an AI name and pick a **model** in the submenu (choosing **Auto** makes only the model automatic). Older models are in the **Legacy models** group.
   - In **Chat** the AI names are **Claude / ChatGPT / Opencode**, and in a **project** they are **Claude Code / Codex / Opencode** (Grok too, if it is installed). Chat and projects simply show the same AI under different names.
   - To work without a paid AI, pick a free model under **Opencode** ([7.5](#75-start-with-free-models-opencode)).
   - At the top of the **Codex** list are **GPT-6.2 Sol** and **GPT-6.2 Astra** (Codex CLI 0.166.0 or later), and earlier versions are under **Legacy models**.
3. Choose the **Effort** after you pick a model yourself. Depending on the model there are steps such as Low · Medium · High · Xhigh · Max, and for a model that does not use effort, such as Haiku 4.5 under legacy models, this choice does not appear.
4. After you send, the button changes to the current model name (for example `Claude Code · Auto`). **Even while the AI is answering** you can change the model and effort, and the new values apply **from the next message you send** (the answer in progress stays as it is).

<img src="assets/en/composer-ai-menu-effort.png" alt="The AI menu after choosing a model (v0.1.91 screen) — the Effort (Low, Medium, High, Xhigh, Max) submenu. It now has a single AI profiles row below it" />

> [!TIP]
> **If you leave the model on Auto**, Saycode picks the model each turn according to difficulty. It handles a typo fix lightly and sends only truly hard problems to a top-tier model. A one-line badge (for example `Auto · Sonnet 5.5 · medium`) stays above the response so you can see how it chose.

<img src="assets/en/auto-route-badge.png" alt="The auto-selection badge above a response — Auto · Sonnet 5.5 · medium" width="640" />

When you choose yourself, the composer button shows the AI logo, the model name and, in gray, the effort (for example `Opus 5.5 High`). If the composer is narrow, things fold in a set order ([6.3](#63-what-to-know-about-the-composer-first)).

**Change the AI or connection in the same conversation**: After the answer has finished, choose a **model of another AI** (for example Claude Code → Codex) or **a model in another section** (saycode plan ↔ AI account) in the same model menu and send your next message, and the conversation carries on in the same conversation without creating a new one. The AI you switched to receives the conversation so far along with your next message, and if you go back to the AI you used before, Saycode wakes that AI's conversation again and passes on only what was said in between. The conversation title and list entry stay as one, and the history marks the place where the AI changed. `Preparing work` may show briefly when you send, and while the AI is answering you see "You can switch the AI once the response finishes." Items that cannot be changed (for example Internal AI) appear grayed out in the menu as **Change in a new conversation**. In Chat you switch only between Claude and ChatGPT of your AI accounts.

> [!NOTE]
> Changing the AI or connection in the same conversation appears only when it is turned on on the server. If you do not see it, use **Continue with an AI tool** in [10.7](#107-continue-and-branch) to carry on in a new conversation.

**Shortcuts**: With focus in the composer, **⌘⇧M** switches to the next model and **⌘⇧L** (Ctrl+Shift+L on Windows) to the next effort (they do nothing when there is only one choice to switch to).

### 7.2 AI profiles — save favorite combinations

1. In a new conversation, choose a specific AI and set the model and effort.
2. In the model button menu, hover over the **AI profiles** row below **Effort** to open its submenu, and click **Save current setup**.
3. From then on, pick a profile from the list in the same submenu to apply the AI, model and work setup all at once. The chosen profile is marked with a check at the top, and the AI, model and effort appear on the right of the **AI profiles** row. Remove it with **Clear profile selection**; to edit or delete, click the manage item in the same submenu.

### 7.3 Set the AI list and defaults

Set the following in **My settings** → **General** → **AI Tools** (old name AI Models).

<img src="assets/en/settings-ai-models.png" alt="My settings → AI Tools (v0.1.91 screen, then called AI Models) — AI accounts on this computer (Claude, ChatGPT, opencode), Connect, and the AI shown in chat switches. The Check connected AI area in this picture is gone; if you sign in to an organization, there is now a card for connecting Claude Code and Codex in the terminal" />

- **AI accounts on this computer** — Shows the connection status of the Claude, ChatGPT and opencode accounts on this PC. Use **Connect** to connect your own account through the browser. In a row's **…** menu, choose **Disconnect**, **Add account** and so on. Accounts that are only signed in on this computer, or whose sign-in has expired, show that status as a message, and you connect them with **Connect** on the row ([2.2](#22-connect-an-ai-account)).
- [Organization] **Connect organization accounts**, **Verify encryption key**, **Test message** — Connect organization AI accounts to this computer and check them.
- **Connect terminal Claude Code and Codex** — Lets Claude Code and Codex in your computer's terminal save conversations to Saycode and connect folders ([7.7](#77-connecting-claude-code-and-codex-in-the-terminal)). [Organization]
- **AI shown in chat** — Hide AIs you do not use from the AI selection list of new conversations (conversations in progress stay as they are).
- **New conversation defaults** — Set the default AI, Model and Effort for new conversations separately with **Chat defaults** and **Project defaults**.
- **Opencode row … → Install** — Install the free models ([7.5](#75-start-with-free-models-opencode)).

If there is a problem with the AI connection in a conversation, the **AI Tools** button in the **AI connection recovery** window opens this screen. To change the AI of a conversation in progress, see [7.1](#71-choose-the-ai-model-and-effort); to hand it over to a new conversation, use Project tools (⋮) → **Continue conversation** → **Continue with an AI tool** ([10.7](#107-continue-and-branch)).

### 7.4 The AI usage window

Click the **AI remaining usage bar** (the bar and number of the selected AI) at the left of the lower row of the composer (next to **⋯**), or the AI item in the bottom bar at the very bottom of the screen ([3.5](#35-bottom-bar)), to see the AI accounts connected to this machine and their remaining usage. The bar in the composer is the value of the one selected AI, so it changes when you change the AI, while the bottom bar has one item per AI side by side (hover to see the limit period). The bar changes to a caution color when 20% or less is left, and to a danger color when everything is used. If a value cannot be read, it shows the reason, such as `Loading`, `Check login` or `Work PC offline`, and shows `—` only when the reason is unknown. If "Checking connection…" shows instead of usage, it is checking, and if it fails the mark disappears and Saycode checks again automatically. If it keeps failing, click **Check again** in the model menu.

<img src="assets/en/ai-usage-popover-crop.png" alt="The AI usage window — the machine name and 1m ago with a refresh icon, Claude and Codex tabs, the Allow personal accounts on this PC switch, and per-account 7-day usage and time left until reset under Accounts on this PC" width="430" />

1. Choose the AI to view with the tabs at the top (**Claude / Codex**, plus Grok if it is installed). If Codex is not installed, the Codex tab does not appear.
2. Under **Accounts on this PC**, see each account's **7 days** usage and the time left until reset. Emails show only the first 2 characters and the last 1, like `ab***z`. Accounts not used in the current conversation appear in gray. As with Claude, when you have several Codex accounts, the connected one is shown first and the rest are folded. If you are chatting with a personal Claude account, a yellow **Personal** badge is placed before the account name.
3. The `1m ago` style text at the top is the time of the last check, and the **Refresh** icon next to it rereads the latest values. Sending just `/usage` in the composer also attaches the same summary to the conversation.
4. If the **Allow personal accounts on this PC** switch is off, the list of personal accounts and its notice are hidden. [Organization] If a message is not sent because of this, the same switch appears next to the notice that personal Claude is turned off and the message was not sent.
5. If you have connected several accounts, turn on **Auto account rotation** and, even if one account hits its limit, Saycode switches to another account automatically. You can also see usage per account. The **All PCs** row appears only when [Developer] **Show all-PC usage** in **Developer feature settings** is on (off by default), and when it is on, the AI checked on other PCs also opens from a separate button in the bottom bar.

> [!NOTE]
> The machine must be online to see real values. An account whose usage could not be checked is left out of the total.

[Signed in] **Choosing an organization account**: If your organization has several Claude accounts, choosing a different one applies not only to new conversations but also to the conversation you are viewing (for a conversation that is answering, **from the next answer**). For a conversation running on an earlier tool or on a personal account, or a conversation on a shared PC, it applies only to new conversations. If you have several Claude accounts and the account of the current conversation is unknown, it shows the remaining amount of the organization account chosen for new conversations (or, if there is none, the limit confirmed in a recent conversation), and hovering over the number shows the source. Compare your usage history over 7, 30 and 90 days under **My settings** → **General** → **Token usage** (large numbers are abbreviated, such as `150M`, and hovering shows every digit; estimated cost is not shown). In some organizations that use the dashboard, this menu is not there, and you check it under **AI token usage** in the dashboard ([3.6](#36-dashboard-and-my-documents)).

### 7.5 Start with free models (Opencode)

**Even without a paid Claude or ChatGPT account**, you can install opencode on this computer and chat right away with free models. If you do have a paid AI, you can install it alongside and pick per conversation.

> [!NOTE]
> **Requirements**: You can install it only when this computer is your own machine and it is online. If your organization limits AI models, you cannot install it, and it does not appear in Windows trial builds.

1. Start from whichever of these is handiest.
   - **My settings** → **General** → **AI Tools**, **…** menu on the Opencode row → **Install**
   - If you turned on [Developer] **Show OpenCode free-model start**, **OpenCode · Start with free models** in the AI menu of a new conversation (right below the ChatGPT and Claude items)
2. Before installing, Saycode shows the **install location** and **Good to know** (offered for a limited time, a retention and training policy that differs by model, and performance that may be lower than paid models) on the **Start with free models** screen. It installs only after you read it and click **Install and start** (**Check and start** if it is already installed).

   <img src="assets/en/onboarding-free-model.png" alt="Start with free models confirmation window — the five Good to know items, the link to check current free models, limits and data policies, and the Back and Check and start buttons (when opencode is already installed)" />

3. When "Ready to start with free models." appears, you are done. In a new conversation, choose **Opencode** on the AI button.
4. In the model list, free models are marked `· Free` and the suggested ones `· Recommended free`. **If you do not choose a model**, a recommended free model is used for each message automatically.

<img src="assets/en/composer-ai-menu-free.png" alt="The Opencode model list in the AI menu — Auto and free models marked Free and Recommended free" />

If no free model is available, Saycode does not send the message and asks you to **Check again**. Check again a little later, or connect another AI. When you hit a free-model limit, Saycode switches automatically to another free model up to 3 times, and it never moves on to a paid model.

**Uninstall** — In the AI menu, **Opencode** → **Uninstall** at the very bottom of the model list → **Uninstall** in the confirmation window. It removes only the opencode that Saycode installed; to use it again, install it with **Start with free models**.

> [!WARNING]
> **Check what you send to a free model.** Free models are offered by OpenCode for a limited time, and **each model has its own data policy**. As of November 1, 2026, the OpenCode Zen documentation says GLM-5.3-Flash Free and DeepSeek V4.1 Flash Free do not retain input and do not train on it, that some models such as Big Pickle may use input to improve the model during the free period, and that the NVIDIA Nemotron models are for trial use only, so you should not submit personal or confidential data. The list and policies can change, so check them yourself in the [OpenCode Zen docs](https://opencode.ai/docs/zen/).
> For company or customer code and confidential material, use only free models whose provider states that they do not retain or train on input, or connect a paid or organization AI.

> [!NOTE]
> The **OpenCode · Start with free models** item appears in the AI menu of a new conversation only when [Developer] **Show OpenCode free-model start** in **Developer feature settings** is on (off by default).

For how much you can use per day, see [20.5](#205-how-much-can-i-use-free-models).

### 7.6 saycode plan and Internal AI

The model menu (the model button under the composer) is **one list**. Under small section headings, the models of **saycode plan**, **AI account** and **Internal AI** appear separately, and **when you choose a model, the connection it belongs to (how it runs) is chosen with it.** There are no separate tabs for choosing a connection. The AI account section is shown in Personal use too.

| Section | What it is | Requirements |
|---|---|---|
| **AI account** | Runs with an AI account you connected, such as Claude or ChatGPT. An AI you have not connected yet is connected with **Connect** in the same list. | Anyone |
| **saycode plan** | Runs on Saycode's flat-rate plan. `N% left this month` appears next to the section heading, and a **Limit reached** badge is added when you hit the limit. The default model is named **say token**. | [Signed in] When your organization offers a plan. If you cannot use it, the reason appears inside the section ("saycode plan is available in organizations that offer it." when your organization does not offer a plan), and new sign-ups get the **Starter** tier for a free period. |
| **Internal AI** | Runs on an in-house LLM that your organization operates. | [Organization] Only when an administrator has registered it and assigned it to you. If nothing is assigned, the section does not appear. |

- **Connection for new conversations**: If you have never started a conversation in this app, your organization's default connection is selected. After that, Saycode remembers, per organization, whether you last started with the saycode plan or an AI account, and a choice you change in the menu applies only to the conversation you are writing. The exception: if you started with an AI account while you were at your saycode plan limit, new conversations start with the AI account until the limit resets.
- **Change the connection in a conversation in progress**: After the response has finished, you can go back and forth between the saycode plan and an AI account in the same conversation by choosing a model in the other section and sending your next message ([7.1](#71-choose-the-ai-model-and-effort)). In a conversation where this cannot be used, the other section appears grayed out as **Change in a new conversation**, and a saycode plan conversation has **Continue on AI account** in the menu, which opens a window for continuing on an AI account with the conversation so far (the AI and model to take over and the range of conversation to pass on → **Continue**).
- **Internal AI**: On your own dedicated machine in the organization, choose **Claude** as the AI, choose a model in the **Internal AI** section, and then send. An Internal AI that the administrator allows on shared PCs can be chosen on shared PCs too; one that is not allowed is disabled, with the reason. Internal AI can be chosen only in a new conversation, and a conversation run on Internal AI cannot be handed over to another AI tool or a new conversation, nor branched. If it cannot start, Saycode shows the reason instead of quietly switching to another connection.
- **saycode plan models**: If your organization provides several models, you pick one per AI, and models that cannot run show **Update needed**. Plus and above can choose GPT-6.2 Sol, and Pro and Max can also choose GPT-6.2 Astra (earlier versions are under **Legacy models**). For Codex models you can choose the effort from Low to Max (fixed at Medium for say token). [Organization] If your organization provides them, **say토큰 Eco** and **say토큰 UltraFast** (Plus and above) appear under these names in the model menu, on the model button of the conversation and in the usage per model (the names stay in Korean in the English app), and when both are offered they appear together in the **say token** submenu.

**saycode plan usage** — The saycode plan has a single limit: **This month**. Click **saycode plan** in the bottom bar at the very bottom of the screen (this also works in a new conversation before you send) to see your tier, a usage bar for this month and the reset date, with **Use by model** and **Token usage** right below the limit information. During the Starter period, the first line shows your free-period usage and its end date. If you turned off the bottom bar, check it with `N% left this month` next to the saycode plan section in the model menu.

**When you reach the limit** — A notice appears below the bar, and below the limit notice in the conversation, the plan you are on is shown, such as "Current plan: Pro plan". In a new conversation you see "Pick an AI account in the model menu to start." If you try to send while at the limit, the **You reached your saycode plan limit** window opens, showing the time left and **Send with AI account** / **Send with Internal AI** / **Connect an AI account** / **OK**, and what you typed stays as it is. To carry on with a conversation in progress, use **Continue on AI account** in the header to continue on your own AI account (it does not switch automatically).

> [!NOTE]
> When your Starter free use ends, a notice with **Request Basic payment on the web** / **Connect a personal AI account** appears above the composer. When free use or a coupon ends, you can see the reason in the saycode plan section and make a **Plan inquiry**. If your organization does not have the saycode plan yet, you can also start a plan inquiry with **Use saycode plan** in the **+** menu next to the AI items in the bottom bar ([3.5](#35-bottom-bar)).

### 7.7 Connecting Claude Code and Codex in the terminal

**This setting lets Claude Code and Codex, which you use in your computer's terminal, save conversations to Saycode and connect folders.** Once connected, you can bring work you did in the terminal into a Saycode project, or hand a new conversation to a project from the terminal.

> [!NOTE]
> **Requirements**: [Organization] You must be signed in and in an organization to see the card; it is not there in Personal use. If an organization administrator turns off external AI tool connections, you see "External AI tool connections are not available in this organization." If your sign-in has expired, you see "Sign in again to connect."

**Connect**

1. In **My settings** → **General** → **AI Tools**, find the **Connect terminal Claude Code and Codex** card.
2. Click **Connect this computer** and the "Connect Claude Code and Codex on this computer?" window opens.
3. Choose the **Tools to connect** (Claude Code / Codex). A tool that is not installed on this computer shows "Not installed on this computer".
4. Choose the **Permission**: **Read only** / **Read + save conversations and connect folders** / **+ delegate conversations** / **+ delegate conversations and request deploys (default)**. A deploy can only be requested; you still have to start it yourself on Saycode's deploy screen.
5. Click **Connect** and the **Connection result** window shows the result for each tool. You can use the Saycode tools **from your next conversation**.

Saycode creates a dedicated key for each tool. For Claude Code it installs the Saycode plugin and saves the key, and for Codex it adds the `saycode-remote` MCP server (the key is saved in `~/.codex/config.toml` and is not shown on screen, so you do not need to copy it). The key is created for the organization you are using now.

- **If you connect again**, the app revokes only the keys it created earlier on this computer for the same tool (keys on other computers stay). For a Codex that is already connected, no new key is created and "Already connected" is shown; to change permissions, choose **Reissue the Codex key**.
- On **Windows**, it is not connected automatically. As the screen explains, create a key under Settings › External AI tools on the Saycode web, then set up Claude Code with the `/plugin configure saycode@saycode` command, and Codex by pasting the content shown on screen into its settings file.
- If you have reached the number of keys you can create, revoke keys you do not use on the same web screen and connect again.

**When a request comes from the terminal after connecting** (macOS), the Saycode Desktop that is signed in on the same computer handles it. You may keep the app window closed.

- **Connect this folder**: connects a terminal folder as a Saycode project.
- **Save conversation**: saves a terminal conversation to the project as a copy, leaving the original untouched.
- **A folder you have not seen before needs your approval once.** An **Allow the request from your terminal?** card appears (with the notification "Saycode needs your approval"); click **Allow** or **Deny**. If you did not ask for it, deny it. A folder you allowed is not asked about again.
- When it finishes, click **Open** in the notification to open the connected project or the saved conversation. If it fails, the reason appears in a notification.
- **Delegate a conversation**: When you hand a conversation to a project from the terminal, a new conversation starts on that project's machine. The first time for each key and project, a **Start the conversation delegated from your terminal?** card shows the project, the external MCP key and the whole prompt it will start with, and asks you to allow it. After that you see a notification each time one starts, and you can stop it with **Stop**. To take back the permission, revoke that key under Settings > External AI tools on the Saycode web.

> [!NOTE]
> To handle a request, this computer must be registered as a work PC and be online, and the organization of the request must match your current organization. A request that arrived while the app was off is flagged for you to check the next time you open the app. On Windows, folder connection and conversation saving requests are not handled yet. A request sent by a conversation opened in the Saycode app is not handled, because that conversation is already in Saycode. Delegating a conversation works only with a key that has delegation permission.

---
## 8. The workspace

**On the right side of the project screen, you check the AI's work by looking at files, changes and the terminal.** It sits next to the center conversation, so you can see the conversation and the work results together.

> [!NOTE]
> **Requirements**: The project must have an **online machine** connected. The **Diff** tab is available only in Git projects. The **Preview** tab and the **Browser** panel are offered only to some organizations, so they do not appear in Personal use or in ordinary accounts ([8.5](#85-browser-and-preview)). The **Say Browser**, where the AI does web tasks inside the app, is separate ([9.5](#95-say-browser)).

### 8.1 Open it and add panels

<img src="assets/en/workspace-add-panel.png" alt="The Add tool panel list after Show tools — three items: Files ⌘⇧E, Terminal ⌃`, Diff ⌃⇧G" />

1. Click **Show tools** at the top right of the project conversation (when collapsing, **Hide tools**; shortcut **⌘⇧B**), and the list **Files** (⌘⇧E) · **Terminal** (⌃`) · **Diff** (⌃⇧G) appears.
2. If a panel is already open, open more tools with the **Add tool panel** icon on the right of the tab row. The same list also has **Open New Terminal to the right** and **Open New Terminal to the below**. The work panel continues from the very top of the window, and its tabs sit in the top row next to the conversation tabs (if you put the panel on the left, or the window is so narrow that it drops below, the tab row is separate above the panel as before).
3. Drag tabs to reorder them and close them with **⌘W**. When you close the last tab, the panel collapses. The tools you had open are remembered per conversation.
4. Drag the divider to adjust the width (you can also use the ←→ arrow keys on the file tree and changed files list dividers). The expand icon at the top right of the workspace widens it.

#### Overview — see the workspace at a glance

Click the **Overview** icon at the right end of the conversation tab row and a small window opens showing the current work status at a glance. Click an item and that tool opens right away.

> [!NOTE]
> In this version the text of this window is hard-coded in Korean, so it is shown in Korean even when the app language is English. The icon's tooltip reads `개요` (Overview), and the headings read `변경` (Changes), `실행 중인 작업` (Running work) and `작업물 · 열린 파일` (Results · Open files).

- **Changes** (`변경`): Shown only in a project with Git connected, with the number of changed lines (+/−). Click it to open the [Diff tab](#83-the-diff-tab).
- **Running work** (`실행 중인 작업`): The number of background terminals and of tasks the AI is working on, and the list of terminals that are open.
- **Results · Open files** (`작업물 · 열린 파일`): The recent results the AI made in this conversation, and the files you have open.

> [!TIP]
> The panel does not open by itself when an answer finishes. Open it yourself. In the panel header's ⋮ menu (or by right-clicking an empty spot), **Panel layout** lets you move the work panel to the left of the conversation.

### 8.2 The Files tab

<img src="assets/en/files-panel.png" alt="The Files tab (v0.1.91 screen) — index.html source open in the center, and on the right the file filter, folder tree, Artifacts and additional directories (now called Additional folders)" />

1. Open **Show tools** → **Files**. The file tree is in the right column, and clicking a file opens it as a **tab** in the center. Changes you have not saved are shown as a **dot** on the tab.
2. Type a name into the **Filter files…** box and the list is filtered right away; press **Enter** to search *file names across the whole project*.
3. To search by what is **inside** files, turn on the **Search file contents** switch on the right of the filter box and press **Enter**. Results are grouped by file, as in `8 results in 2 files`, with line numbers and highlighted search terms; click a line to open that file. Turn the switch off and you go back to name search, and your search term stays. Name search and content search also work on Windows machines (paths that reach outside the project through links or junctions are not searched).

<img src="assets/en/file-search-content.png" alt="Content search results — a list grouped by file with the search term highlighted, and the N results in N files count" />

4. The icons above the tree do **New file · New folder · Upload files · Refresh files · collapse/expand folders · Reveal in Finder**. If a file does not show, click refresh. A file row's ⋮ menu (or right-click) has **Add to chat · Reveal in Finder · Rename · Duplicate · Delete**, and the download button on a folder row saves it as `FolderName.zip`.
5. Documents, images and HTML the AI created are gathered in one place in **Artifacts** at the bottom of the list (just above **Additional folders**). In the window, choose **This conversation / This project** and search.
   - **Additional folders**: To let the AI also use a folder outside the project, click the sidebar project's ⋮ → **Add folder** (or the button next to **Additional folders** in the file tree). In the **Project folders** window, choose a permission for each folder (Read only, Read/write) and click **Save**. Permissions are shown as icons and apply from new or resumed conversations onward (up to 8 folders).
6. HTML files open as a rendered screen, and the **View source** / **Preview** button in the tree header switches between code and screen. `.csv`/`.tsv` files open with **View as table**.

#### Edit a file directly

Edit an open file right there and save with **⌘S** (**Ctrl+S** on Windows). Edit HTML and Markdown in **View source**. If you close a tab without saving, the app asks whether to discard. Files the AI changed show up in the open tab right away, and if you have unsaved edits, the app does not overwrite them and shows a notice that the AI changed the file instead.

<img src="assets/en/file-tabs-edit.png" alt="A file opened as a tab and edited — the index.html tab shows a dot for unsaved changes" />

Right-click a file tab for Close, **Copy Path** (the absolute path), **Reveal in File Tree**, **Split right**, **Reload from Disk** and more.

### 8.3 The Diff tab

See at a glance the files the AI changed and the lines that changed.

<img src="assets/en/workspace-diff.png" alt="Diff tab (v0.1.91 screen) — on the right the scope tabs and the changed files list, in the center a side-by-side diff. Now the list starts closed with the first file opened wide, and there is a commit area below the list" />

1. Open **Add tool panel** → **Diff** (⌃⇧G). You can also open it with **View turn changes** on the changes card under an answer ([6.8](#68-after-a-response)). When it opens, the changes list is closed and the first file's diff is shown wide in single-file view.
2. Choose the scope — **Uncommitted** (changes not yet committed) / **All** / **By turn**.
   - **By turn** — View by the unit of one AI answer (a turn). Choose among **This turn / Since last turn / Since chat start**.

<img src="assets/en/workspace-diff-turns.png" alt="The By turn view of the Diff tab — choosing This turn, Since last turn or Since chat start, and the changed files list for this turn" />

3. Open and close the changed files list with the **Project files** button at the top right, and adjust its width by dragging the border between the list and the diff left or right (with focus on the border, the ←/→ keys work too). The width is remembered on this device, the same as the file tree. Click a file and its diff opens; the **Side-by-side diff** button switches between side-by-side and inline views. You can attach a review comment to a changed line and send it to the AI.
4. Filter the list with **Find by file name or changed lines**, and search inside a diff with **⌘F**.
5. Type in the **Commit message** box below the list and click **Commit** to commit right away (**Generate with AI** appears when you turned it on in development automation, [11.7](#117-file-checkpoints-and-commits)).

> [!NOTE]
> **By turn** is recorded in conversations you created and is supported in macOS and Linux local Git environments. Finished turns are read-only, so you cannot attach line comments.

### 8.4 The Terminal tab

This is a real shell attached to the machine. It stays alive when you switch tabs, and if the connection drops it reconnects by itself. Its colors follow the app theme (a white background in the light theme). When the shell exits, **Exited** with the exit code and **Reopen** appear over the terminal, and Enter reopens it too. The bottom terminal you can use on any screen is in [8.7](#87-bottom-terminal).

- **⌘F** searches in the terminal, and the right-click menu has copy and paste.
- Split the terminal with **Open New Terminal to the right / Open New Terminal to the below** in **Add tool panel** (⌘⌥T / ⌘⌥⇧T).
- Change the font, font size, **Show typing early** and **AI response status** in **My settings** → **Develop** → **Terminal**.

**Send terminal output to the conversation** — Drag to select the output, then press **⌘L** (**Ctrl+L** on Windows), and you see the notice "Added to the chat composer." and a `Terminal · N lines` card is attached to the composer. Secrets are masked, and nothing is sent automatically. If nothing is selected, the shortcut goes to the shell as usual.

<img src="assets/en/terminal-add-to-chat.png" alt="Output selected in the work panel terminal and added to the conversation — a Terminal · 5 lines card attached above the composer" />

> [!TIP]
> If you open so many terminals that you hit the limit, choose the terminal to end in **Manage open terminals** in the notice and click **End terminal and open a new one**.

### 8.5 Browser and preview

In Personal use and ordinary accounts, you see results like this.

- **Inside the answer**: Results the AI made, such as HTML, show up right inside the answer, and you download or share them with **Save** and **Public link** on the file card below.
- **In the Files tab**: Open an HTML file from **Show tools** → **Files** and the rendered screen appears; switch between code and screen with **View source ↔ Preview** ([8.2](#82-the-files-tab)).
- **An app you started yourself**: Start the dev server in the terminal, then open an address such as `http://localhost:5173` in this computer's browser.

> [!NOTE]
> The **Preview** tab (shows the dev server screen inside the app) and the **Browser** panel (opens the machine's `localhost` app inside the app) are still offered first to only some organizations. In Personal use and ordinary accounts they do not appear in the Add tool panel list, you cannot turn them on with Developer feature settings either, and the browser shortcuts do not appear in My settings → Shortcuts. The feature for seeing a screen and fixing it is in [Chapter 9](#9-see-it-fix-it), and the **Say Browser**, which you turn on in Developer feature settings, is in [9.5](#95-say-browser).

### 8.6 Viewing a pull request

[Signed in] Click a GitHub PR link in a conversation and the right-hand workspace panel lets you read the PR's description, comments, reviews and commits in chronological order (hold Shift while clicking to open the external browser). In the **Files** tab you see the full diff and add line comments, hand fixes to the AI with **Fix review comments**, and, when the conditions are met, merge with **Merge** → **Merge** in the merge status below. `gh` must be installed and signed in on the machine, and only GitHub repositories are supported. This could not be checked on a Personal use screen, so it is written from the release notes.

### 8.7 Bottom terminal

**You can open a terminal at the bottom of any screen.** It opens as a bottom panel across the full width to the right of the sidebar, so it opens even when you have no project.

1. Press **⌘J** (**Ctrl+J** on Windows), or click the **Open current work PC terminal** icon at the top right of the start screen (Chat · Project). You can change the key in **My settings** → **Shortcuts** under **Show or hide bottom terminal**.
2. If the open project is on the same machine, it starts in that folder; if not, it starts in your home folder (`~`).
3. To hide it, press the same key again, or click **Hide terminal** (⌄) on the right of the tab row. When you open it again, you continue in the same terminal.

<img src="assets/en/bottom-terminal.png" alt="Bottom terminal — a terminal opened below the project conversation, with a folder-name tab, the new terminal tab + button and the hide icon" />

- **Tabs**: Click **+** (**New terminal tab**) to open a new terminal, drag tabs to reorder them, and close them with **X**. Each tab has its own shell, so work that is running keeps going even when you hide the panel. When you close the last tab, the panel hides, and unlike the right-hand panel, you cannot split it.
- **Height**: Drag the top edge to adjust it (up to 70%). You cannot move it to the top, left or right.
- **Attach to the conversation**: Drag to select output, then click the **Add to chat** button, right-click, or press **⌘L**, and it goes into the composer of the project conversation now shown in the center (the focused one if the screen is split) as a `Terminal · N lines` card.
- A tab whose shell has exited gets an exit mark next to its name.

### 8.8 Attach files to the conversation

**To tell the AI about a file or a piece of code, attach it to the conversation.** The AI receives the path (for code, the line numbers and the code you selected), not the file contents, and reads it itself.

| Way | Result |
|---|---|
| **The dashed chip above the composer** | The file you last looked at in the right panel is offered as a chip such as `index.html +`. If you send as is, that file's path goes along. Remove it with X and it is not sent this time. |
| **Right-click in the file tree → Add to chat** | Click **Add to chat** at the top of a file or folder menu and `@path` is put in the composer. You can also type `@` in the composer to find and insert project files (**Git changes** items such as `@diff`, `@staged` and `@git:1` show up there too). |
| **Select code → ⌘L** | Drag to select code in the editor, then press **⌘L** (**Ctrl+L** on Windows). A chip such as `A  index.html 24–26` appears in the composer (A, B… in order), and the AI receives the path, line numbers and the selected code. |

<img src="assets/en/attach-to-chat.png" alt="Chips above the composer — the A index.html 24–26 chip for code selected in the editor, and the dashed index.html + chip" />

> [!TIP]
> You can change **⌘L** in **My settings** → **Shortcuts**. How to attach terminal output is in [8.4](#84-the-terminal-tab).

---
## 9. See it, fix it

> [!IMPORTANT]
> The **element picking, design adjusting and browser toolbar** in 9.1–9.4, and the **AI browser**, are still offered first to some organizations. They do not appear in Personal use or in ordinary accounts, and you cannot turn them on with Developer feature settings either. [9.5 Say Browser](#95-say-browser), where the AI does web tasks in the browser inside the app, is separate from them, and you turn it on in Developer feature settings.

**This feature lets you pick an element you dislike directly on the running screen and ask the AI to fix it.** Use it when a project conversation is open and the app you want to fix is running on the machine.

### 9.1 Pick elements and put them in the annotation tray

In the **Browser** panel, click the element picker button and click the element to fix, and it is put as one row in the tray below (up to 20). In each row, write a comment and choose the intent (**Fix this / Question / For reference**), and you can mark the screenshot with a pen or rectangle. Click **Send all** and the request text and screenshots go into the conversation composer; check the content and send it yourself.

### 9.2 Adjust design — try values yourself

In an element's row in the tray, change the **Spacing**, **Layout** and **Text** values and they apply to the page right away, so you can see the result with your own eyes. The change is only temporary and disappears when you refresh, so use **Send change request** to put the before → after values in the composer and have the AI apply them to the source code.

### 9.3 The browser toolbar

Besides picking elements, there are collecting console and network errors, the viewport (desktop, tablet, mobile), importing cookies and opening in a new window. For the Browser panel, see [8.5](#85-browser-and-preview).

### 9.4 Hand web tasks to the AI browser

This feature lets the AI open web pages and operate them itself in a dedicated Chrome window that is separate from your own Chrome. Ask for it with composer **+** → **Use browser for this request**. It needs Google Chrome and a signed-in account, and this item and the **My settings** → **AI** → **AI browser** settings tab are shown only to the same organizations as above. What anyone can use:

- **Say Browser**: the AI does web tasks in the browser built into the app ([9.5](#95-say-browser)).
- Connect **Ego Lite** and then attach `#ego-browser` to your request in the composer, or connect **Aside** and attach `#aside-browser` ([16.2](#162-install-extensions)).
- **Browser control**: Connect the Chrome you normally use directly to Saycode so the AI can read and operate its tabs. In the desktop app of a signed-in account, connect it with **My settings** → **Browser control** (or the card of the same name in Integrations/Extensions) ([16.5](#165-browser-control)).

In organizations where the AI browser is offered, you can click **Take control** in the **AI Browser** console to operate the page yourself, then give it back to the AI with **Release control**.

> [!TIP]
> What anyone can do right now: describe in words exactly what you want to change, or paste a screenshot or files into the composer to show it. You can point to code with **⌘L** or `@` ([8.8](#88-attach-files-to-the-conversation)).

### 9.5 Say Browser

**This feature lets the AI open web pages, move around and type, all in a browser built into the app.** You make a request in the chat on the left, the AI works in the tab on the right, and it is separate from your own Chrome, so there is nothing to install.

> [!NOTE]
> **Requirements**: It works only in a supported **Codex or Claude conversation** on this computer (otherwise you see "Say Browser requires a supported Codex or Claude chat on this computer."). [Developer] To show **Say Browser** (the globe icon) in the icon rail, turn on **Show AI Browser shortcuts** in **Developer feature settings** ([3.4](#34-developer-feature-settings)). Whether it appears depending on the account type could not be checked.

**Try it**

1. Turn on **Show AI Browser shortcuts**, then click **Say Browser** in the icon rail. The left is the conversation and the right is the browser tab. A new conversation starts with an empty tab.
2. Type your request in the conversation on the left. The AI opens pages in the tab on the right and moves and types there. The web page fills the area under the address bar with no margin.

   > *"Find the price of the same product at two shopping sites and compare them."*

3. To open an address yourself, type it in the address bar. If the tab on the right is empty, enter an address, or ask the AI to open a site you used before.
4. Use the **New chat** icon in the left header to start a new conversation, and use **Chat history** to pick an active conversation started on this device and carry on.

**Tools you can use**

- **Several tabs** — Open more with **New tab** at the right of the tab row, click a tab to switch, and close it with its X. You can open **up to 8** in one conversation ("You can open up to 8 tabs."). Pages in hidden tabs stay as they are, and tabs in the same conversation share their login state. The AI also handles several tabs, so you can ask, *"Open the two sites in separate tabs and compare them."*
- **Viewport** — Change the screen size with **Viewport** next to the address bar to see mobile and tablet screens (**Responsive (fill)**, **Mobile · 375×667**, **Tablet · 768×1024** and so on).
- **Capture screen to chat** — Click the camera-shaped button at the right of the address bar and what you see becomes one picture attached to the chat box on the left, with "Added to the chat box." It is not sent automatically, so check the picture, type your request and send it yourself. It helps when the AI has trouble reading the screen itself, such as a page full of ads. If the AI is answering or a question is open, you see "The message box can’t take it right now. Try again once the reply or question is finished." Click again once it is finished.
- **Site permissions** — When the AI is about to type or click on a page, the **Say Browser site permissions** window opens and shows the address and the action (the text to type). Check it and click **Allow**. If you tick **Always allow typing and clicking on this site** and allow, you are not asked again on that site, even after you restart the app. Click **Site permissions** (the shield icon) next to the address bar to see the current state, and if it is set to always allow, return it with **Ask again**.

**Sites that need a login** — Say Browser clears the login state in every new conversation. If you save a site's login in the [Login vault](#147-login-vault), the AI logs in through an approval card without receiving the password (the card appears in the conversation on the left of Say Browser, and for a new site that is not in the vault you can save it and log in right from the card). Do captchas and two-step verification yourself. On Windows too, you can use the login vault in Say Browser.

**Carry on with an existing Chat in Say Browser** — Open a saved Chat of yours and click **Open in Say Browser** in the header, and the earlier conversation history opens on the left and the built-in tab on the right. It appears only in active Chats you made. A Chat you started new in Say Browser gets a globe mark before its title in this device's sidebar list.

---
## 10. Manage conversations

**So you do not get lost when conversations pile up, skim them, tidy them, find them and continue them.**

### 10.1 Conversation summary and the message rail

> [!NOTE]
> **Requirements**: It appears in project conversations with **2 or more of your messages**, and not in Chat. To open the conversation summary panel, [Developer] **Show conversation summary menu item** under **Developer feature settings** in the profile menu must be on.

<img src="assets/en/conversation-summary.png" alt="The conversation summary panel pinned beside the conversation — Plan and Outputs (Changed files, Request 4) items, and the message navigation dots at the right edge" />

1. The **rail** at the right edge of the conversation has one dot for each of your requests. Hover over a dot to see `Request N: …`, and click it to jump to that message.
2. [Developer] Click **⋮** in the conversation header → **Show conversation summary** (right below **Search this conversation**) and a panel opens showing this conversation's **plans · outputs (changed files and so on) · PRs · commits · background tasks** at a glance. To close it, click the ✕ on the panel.
3. Click a panel item to jump to the message where that work product appeared.
4. Click the **pin** icon at the top of the panel and it stays pinned beside the conversation. It closes when you go to another conversation or reopen the app.

### 10.2 Open conversation tabs

- Open a new tab with **⌘T**, drag tabs to reorder, and close with **⌘W**. **⌘⇧[** / **⌘⇧]** (Ctrl+PageUp / Ctrl+PageDown on Windows) move to the tab on the left or right, **⌘⇧T** reopens a closed tab and **⌘⇧J** jumps straight to a conversation waiting on a question or approval (all shortcuts in [Chapter 19](#19-keyboard-shortcuts)). The tab row is what you see when **Multi-chat mode** is on ([10.9](#109-multi-chat-mode-and-split-view)). If there is already a new conversation tab that you have not sent yet, clicking **New chat** again does not create another tab; it shows that tab (your draft stays), so press **⌘T** to open more tabs.
- The tab row is in the top bar at the very top of the window, and it shows the open conversations of **Chat and all projects** (Saybot conversations too) together in one row. A speech-bubble icon marks a Chat and a box icon a project conversation. Switching Chat/Project in the sidebar leaves the tab row as it is. When the tabs overflow, scroll sideways with the mouse wheel over the list, or pick one from **Show other conversation tabs**.
- Tabs carry status badges such as `Awaiting input` and `In review`. While background work (build or test watching, child conversations) is running, a **N background tasks running** badge appears and the conversation is not marked done.
- **Right-click** a tab to see items such as **Close**, **Close other tabs**, **Close All** and the split commands.

### 10.3 Pin

1. Hover over a conversation row and click the **pin button** that appears, or right-click the conversation row and choose **Pin conversation**. It gathers in the **Pinned conversations** area at the top of the list.
2. Drag pinned conversations to reorder them, and **⌘1~9** (Ctrl+1~9 on Windows) opens the first nine conversations right away.
3. To unpin, click the pin button again. [Signed in] With a signed-in account, the same pinned list appears on other PCs and on the web.

### 10.4 Archive — tidy up what you do not need now

<img src="assets/en/sidebar-conversation-menu-crop.png" alt="The project conversation ⋮ menu (v0.1.91 screen — now you right-click the conversation row to open the same menu) — Archive, Snooze (1 hour, 4 hours, Tomorrow 9 AM, Next Monday 9 AM), Rename, Copy conversation text, Copy conversation ID, Delete conversation" width="440" />

1. Hover over a conversation row and click the **Archive** icon that appears. To open the full menu, **right-click** the conversation row.
2. It disappears from the list **right away, without a confirmation window**, and an "Archived the conversation." notice shows for about **10 seconds**.
3. If it was a mistake, press **⌘Z** (Ctrl+Z on Windows) outside any text field while the notice is showing. The notice's **Go to archive** button opens the [conversation archive](#106-the-conversation-archive-and-auto-archive).

The right-click menu has **Pin conversation** below **Archive**, and also **Rename** (type in the small window, then click **Save**), **Copy conversation text**, **Copy conversation ID** and **Delete conversation** (it cannot be undone after you confirm), and project conversations also have **Snooze**. [Developer] If you turned on Saybot, **Hand to a bot…** appears too ([12.4](#124-saybot-experimental)). [Signed in] **Share with organization** does not appear in Personal use.

> [!TIP]
> **Several conversations at once**: Hold **Shift** and click conversations to select them, then choose **Archive N selected** or **Delete N selected** from the right-click menu (or ⋮). If any conversation has a worktree attached, choose **Archive** or **Archive & delete worktree** in the confirmation window (archiving a single conversation does not delete the worktree). For a conversation whose PR has been merged, you can also archive it with **Archive** in the popup that appears when you hover over it in the sidebar.

> [!NOTE]
> A conversation whose response ended in failure gets a **red diamond dot** (`Failed, not yet opened`) in the sidebar. The dot goes away only when you read that conversation yourself (open it, click the composer or send a message).

When you archive a project conversation, **you stay in that project.** If another conversation tab of the same project is open, the nearest one opens; if not, that project's new conversation start screen opens (when you close a tab with its X, you move to the neighboring tab).

If a project has only **automated chats** started by schedules, so that they are hidden from the project list, a **Show automated chats** button appears in the list. Click it to see the scheduled conversations, and hide them again with **Hide automated chats**.

### 10.5 Snooze

Move a conversation out of the list until a time you choose. It returns to its original place when the time comes or when the AI waits for an answer through an approval or question.

1. Right-click the conversation row (or click its **⋮**) and choose **Snooze**.
2. Choose among **1 hour / 4 hours / Tomorrow, 9 AM / Next Monday, 9 AM**.
3. Expand **Snoozed N** below the project list to see snoozed conversations with the time remaining. Click the **eye button (Show again)** to return a conversation to the original list right away.

> [!NOTE]
> It can be used **only in project conversations** (the Chat conversation menu does not have it). The snoozed state is stored **only on this computer**, and you can cancel it with ⌘Z right after snoozing.

### 10.6 The conversation archive and auto-archive

Find archived conversations in **My settings** → **General** → **Conversation archive**.

<img src="assets/en/settings-archive.png" alt="My settings → Conversation archive — two Auto-archive switches, Search archived conversations, and the Unarchive button on an archived conversation row" />

1. At the top, check the **Auto-archive** rules, and find archived conversations with **Search archived conversations**.
2. Click **Unarchive** on the right of a conversation row, then click **Unarchive** once more in the "Unarchive this conversation?" confirmation window. It appears again in the left-hand list with its earlier title and history kept, and the AI does not run automatically.

> [!NOTE]
> Find archived Chat conversations in the archive's **Chat archive** tab and **Unarchive** them there (Personal use included).

**Auto-archive** is the two switches at the top of the archive (off by default). When they are on, conversations you started are archived automatically while the app is open, and conversations you took out of the archive are not archived again.

- **Archive when the PR is merged or closed**
- **Archive after a period without activity** + **Inactive for** (1–90 days, default 14 days)

A conversation is not archived if a branch PR or a **linked PR** is still open. Conversations that are responding, waiting for input, recently active, open on screen or pinned are postponed, and worktrees are not deleted. (Experimental) Automatic archiving of a conversation whose tasks handed to Saybot have all finished is covered in [12.4](#124-saybot-experimental).

### 10.7 Continue and branch

From Project tools (⋮) → **Continue conversation**, start a new conversation while leaving the current one as it is.

| Menu | What it does |
|---|---|
| **Continue with an AI tool** | Starts a new conversation with a different AI (for example Claude → Codex) or a different model of the same AI. In the window, choose the AI tool to take over, the **Connection** (AI account, saycode plan, Internal AI), the model and **How much context to send**, then click **Continue**. The original conversation stays as it is. |
| **Branch with the same AI** | Creates a **branch conversation** that duplicates the history so far with the same AI so you can try a different direction. Choose what to copy (**Whole conversation** or **Up to a message**), click **Create branch**, and a new tab opens with a **Branched from** link in its header. A branch shares the **same working folder** as the original conversation. |
| **Continue in terminal** | Copies a command to continue the conversation in a terminal (for Claude and Codex conversations; not available for saycode plan conversations). |
| **Move this conversation to a worktree** / **Move this conversation back to the main folder** | Moves a conversation in progress, along with its changes, to a new worktree, or back. A conversation in a worktree shows **Move this conversation back to the main folder** ([11.6](#116-worktree-safety-net)). |

To change the AI or connection **in the same conversation**, without creating a new one, use the model menu in [7.1](#71-choose-the-ai-model-and-effort) (after the response has finished).

In a new conversation with no AI history yet, only **Continue with an AI tool** is available and the others are grayed out with the reason shown. Open the menu again after you have exchanged one message.

<img src="assets/en/conversation-continue-menu.png" alt="Project tools (⋮) → Continue conversation menu (v0.1.91 screen) — Continue with another agent (now Continue with an AI tool), Branch with the same AI, Continue in terminal, Move this conversation to a worktree" />

The continued conversation shows only the last question and answer of the original conversation, with a `Continues from here` divider below them. Expand the earlier content with the **Continued from an earlier conversation** row at the top; the AI receives the whole context.

- **In Chat**: Use **⋮ → Continue with an AI tool** in the Chat conversation header to carry on in a new Chat. The new Chat is created on the same machine with an AI account and opens in a new tab; you also use this to move a saycode plan Chat to your own AI account.
- **Up to a specific message**: Click **Continue from here** next to a message's copy icon to pass on only the conversation up to that message ([6.8](#68-after-a-response)).

**Shortcut**: In a Claude conversation in a project, hover over the last AI answer of a turn and click the **Branch from here** icon that appears, and the same window opens with that answer already chosen as the last message to keep.

In addition:

- In a project conversation, hover over one of your messages and click **Rewrite from here**, and a new conversation opens with the conversation up to just before that message and your original message filled into the composer (Claude conversations). The original conversation stays as it is, and the button is disabled if the AI history is not linked. In a conversation with file checkpoints on, it first asks whether to roll the files back too ([11.7](#117-file-checkpoints-and-commits)).
- Use Project tools → **Continue a chat started outside the app** to bring in a Claude or Codex conversation started outside the app (such as in a terminal) in this project's folder. If the CLI on the machine is too old to continue it, you can only **View read-only**.
- In Project tools (⋮) (the more menu of a Chat conversation does not have it), **Session lifetime** lets you choose, for that conversation only, the default, 1, 4, 8 or 24 hours, or **No idle shutdown**.

### 10.8 Find — conversation search and quick open

| Method | Shortcut | What it does |
|---|---|---|
| **Search this conversation** | ⌘F | Find and jump to a word inside the open conversation (in a project conversation, ⋮ → **Search this conversation**, and in Chat, right-click in the body → **Find in conversation**, do the same). |
| **Search conversations** | ⌘K or ⌘⇧F | Both shortcuts open the same **unified search** window. Choose the scope with the filters at the top, **All · Chat · Projects · Artifacts**, and find a word in conversation titles, your requests and AI responses. With the **Chat** filter, personal Chat conversations are found too. You can also open it with the magnifier icon in the top bar at the very top of the app. |
| **Quick Open** | ⌘P | Type a project, conversation or file name to open it right away. Filter conversations with the **Waiting on you · Working · Done, unread** badges under the input box (or turn them on with `b `, `w `, `d `). Type **>** first (⌘⇧P opens it directly) and only **commands** appear. Commands are ordered by how often they are used, such as new conversation, new project, conversation search and Work board, with screen splitting at the very bottom; in a project conversation there is also **Open diff**. |

**Search this conversation** puts a highlighted border on the matching message and shows the result count, for example "Match found. 1 of 1". **Enter** goes to the next result and **Shift+Enter** to the previous one. You can open the unified search window with **Search all conversations**.

<img src="assets/en/conversation-find.png" alt="The ⌘F find bar in a project conversation — search word, match case, search, close, Search all conversations, and Match found. 1 of 1" />

Before you type a search term, the unified search window shows **Recent chats** (**Recent project chats** under the **Projects** filter, and **Recent artifacts** under the **Artifacts** filter). If you choose the **Projects** filter, a project selector appears on the right, and you can narrow the scope to **All projects** or a single project; under the **Artifacts** filter you find a project's artifacts and open them right away. Conversation search has **Local search** and **Semantic** tabs. Click a result to jump to the matching message (a draft you were writing stays as it is), and Cmd-click to open it in a new tab. **Semantic** finds by meaning, but only among the memories stored on the machine of the active project.

<img src="assets/en/quick-open-commands.png" alt="The command list opened by typing > in Quick Open (v0.1.91 screen; the command order and badges differ now) — Conversation search, Work board, Toggle sidebar, Project search, Open settings and more" width="620" />

If you type a keyword in the search box above the Chat and Project lists in the sidebar, the list of the selected tab narrows right away (go back with the clear button or Esc).

> [!NOTE]
> To use conversation search, **My settings** → **General** → **Conversation search** → **Enable conversation search** must be on (on by default). You can clear stored search data with **Delete search index**.

### 10.9 Multi-chat mode and split view

Choose whether to keep several conversation tabs open or to see just one conversation in large view, and split the screen into panes to watch several conversations at once.

> [!NOTE]
> **Requirements**: It can be used in Personal use too. **Multi-chat mode** is the `Multi-chat mode` switch in the profile menu ("Open conversations in multiple tabs and work like an IDE. When off, one conversation is shown at a time."), and it is separate from the [Developer] features you turn on under **Developer feature settings** ([3.4](#34-developer-feature-settings)).

**Turn Multi-chat mode on and off**

1. Click the **profile** at the bottom of the icon rail on the left to open the account menu.
2. Click the **Multi-chat mode** switch right below **My settings**. It applies right away, and the menu stays open.

<img src="assets/en/profile-menu-crop.png" alt="The profile menu (v0.1.91 screen) — the Multi-chat mode switch (then called Developer mode, on) under My settings, Developer feature settings, and the Dark mode switch" width="300" />

It is **on** by default, so you work with several tabs. When you turn it off, **only one conversation** shows in the center, and instead of the tab row, only the conversation title in one line and the right-panel icon appear at the top. The project name and **⋮** stay on the line below. Turning it off does not remove your open tabs, and they come back as they were when you turn it on again.

**Split the view into panes** (while Multi-chat mode is on)

You can split the screen into up to **4 panes** (4×4) in each direction, horizontally and vertically, to watch several conversations at once.

1. Choose **Split Chat right** (⌘⌥C) or **Split Chat down** (⌘⌥⇧C). You can also **right-click** a tab and choose a split, or **drag a tab to the edge of a pane**.
2. After the split, each pane gets its own tab row, and you can drag tabs to other panes. **+ New chat** opens in the pane you are in now.
3. When you close the last tab of a pane, that pane disappears.
4. **Close split** does not close the tabs; it only **moves** them to another pane.

<img src="assets/en/split-view.png" alt="A screen split into two conversations — each pane has its own tab row and composer" />

- File and terminal tabs are split the same way. Drag the tab in the right-hand workspace panel, or use **Split right** and **Split down** in the tab's right-click menu ([8.2](#82-the-files-tab), [8.4](#84-the-terminal-tab)).

---
## 11. Work completion

**This is the last stage, where you check the changes the AI made, leave a commit or a PR, and tidy up the conversation.** Everything starts from the one **Work completion** menu in the upper row of the composer.

> [!NOTE]
> **Requirements**: It appears only in project conversations that have already started. The upper row of the composer starts collapsed, so click **Repository** at the top right to expand it (it is also hidden while an AI question screen is showing). **Commit now** is on only in a **conversation opened in a worktree**, and in a worktree conversation with a remote repository connected, **Commit & PR** appears in its place. Items you cannot use are grayed out, and the reason appears as a tooltip when you hover over them or select them with the arrow keys (for Commit & PR, the reason is written below the item).

### 11.1 The Work completion menu

1. Open a project conversation.
2. Click the **Work completion** button at the **far right** of the upper row of the composer.
3. Choose the item you want from the menu.

<img src="assets/en/work-finish-menu.png" alt="Work completion menu (conversation not in a worktree, no remote repository, v0.1.91 screen) — Self review, grayed-out Commit now with 'Available in worktree sessions.', Archive & Done, Request independent review…, Advanced settings…" />

| Menu | One-line description |
|---|---|
| **Self review** | The AI working now checks the changes and fixes problems itself. |
| **Request independent review…** | A different AI reviews read-only and only hands back the result. |
| **Commit & PR** | Hands over review, tests, commit, push, PR creation, CI and review-bot handling, and even the merge. Shown in a worktree conversation that has a remote repository. |
| **Commit now** | Saves the changes as a local commit. It is on only in a worktree conversation, and when a remote is connected it turns into **Commit & PR**. |
| **Archive & Done** | Archives the conversation and wraps it up. |
| **Advanced settings…** | Set the number of rounds, the independent reviewer and the confirmation before finishing. |

<img src="assets/en/work-finish-menu-with-remote.png" alt="Work completion menu (worktree conversation, after one review) — Start a new self review with 'Repeat review ended after 1 round(s)', Commit & PR, Archive & Done, Request independent review…, Advanced settings…" />

If the AI is responding when you click **Self review** or **Commit & PR**, the request goes into the **queue** and runs after the response ends.

### 11.2 Self review

1. Click **Work completion** → **Self review**.
2. A request labeled `Sent by self-review` and a **Self-review · round 1/7** marker appear in the conversation, and the same AI checks the changes and fixes problems itself. If findings of **medium or higher** come up, it continues for the **number of rounds** you set, and if there are none it ends in the first round.
3. To stop midway, click **Stop self review**. After it ends, the first item in the menu changes to **Start a new self review**.

<img src="assets/en/self-review-result.png" alt="Self review result — a JSON block with the check results and the bold summary Done · 1 finding, the notice 'Repeat review ended after 1 round(s) — only low/nit findings in this round', and an In review badge on the conversation tab" />

When the review ends, the check results (JSON) and a bold **Done · N findings** summary (**Done · 1 finding** when there is one) are added at the end of the AI's answer, and below it a notice such as "Repeat review ended after 1 round(s) — only low/nit findings in this round" appears. During the review, an **In review** badge is shown on the conversation tab.

Change the number of rounds under **Work completion → Advanced settings…** in **Self review rounds** (default 7).

### 11.3 Request independent review

Use this when you want an **AI other than the one that wrote the code** to review with fresh eyes. The reviewer works in a new conversation separate from the current one, **read-only** (no file edits, commits or pushes).

<img src="assets/en/independent-review-modal.png" alt="Independent review window, Request independent review tab — choosing Agent, Model, Effort and Review focus, the Cancel and Request independent review buttons, and the Review history tab" />

1. Click **Work completion** → **Request independent review…**.
2. Choose the **Agent · Model · Effort · Review focus** (General / Bugs & regressions / Security). A combination different from the AI that wrote the code is selected first (for example Codex in a conversation worked on with Claude).
3. Click the **Request independent review** button. On success it moves to the **Review history** tab, where you can see progress and results.

> [!NOTE]
> The read-only restriction applies only to Claude reviewers. On the Work board, such cards carry a **Read only** badge.

### 11.4 Commit & PR

1. Click **Work completion** → **Commit & PR**. It is requested right away, without a confirmation window.
2. After the AI creates the PR, it handles **CI failures, review-bot findings, stacked PRs and conflicts**, and once everything passes, it even **merges into the base branch**.
3. If conditions remain, such as no bot verdict or a required approving review still outstanding, it **does not merge** and reports what is left.
4. Follow progress in the **PR number chip** above the composer (open, merged, closed, with the CI badge) and in the [pull request view](#86-viewing-a-pull-request). If several PRs are linked, the chip carries `+N`, and clicking it opens the list.
5. You can raise a PR from an ordinary working branch of a connected GitHub repository as well as from a worktree. If a PR is open, the AI can push again, or you can hand **Fix review comments** and **Resolve conflict** to the AI, and merge or **auto-merge** are available. The PR list appears when there is a PR to check in this conversation, and to attach just the address of a PR you already made to the conversation, use **Add PR link to conversation** in Project tools (⋮). Even if the PR details cannot be loaded, you can open it from the saved link, and the same window looks it up again.

> [!IMPORTANT]
> Without a remote repository, a PR cannot be created, and you can go only as far as **Commit now** (a local commit). Creating a PR needs a GitHub repository connection and a `gh` login on the machine ([Signed in]).

### 11.5 Archive & Done

1. Click **Work completion** → **Archive & Done**.
2. The conversation is archived, and the "Archived the conversation." notice shows a **Go to archive** button. To undo, press ⌘Z while the notice is showing. The worktree is not deleted.
3. If you turn on **Confirm before Archive & Done** in **Advanced settings…**, a confirmation window ("Archive "…" and move it to Done?") appears before archiving (off by default).

To tidy up the worktree too, select several conversations in the sidebar and use **Archive & delete worktree**, or delete from the [worktree list](#116-worktree-safety-net).

### 11.6 Worktree safety net

A **worktree** is a copy of the working folder created for each conversation, so even when several conversations run at once they do not collide. Turn it on with the **Work copy** checkbox in the upper row of the composer on the new conversation screen. Saycode puts safeguards in place so that work is not lost even if you delete a worktree.

- A **new worktree starts from the latest remote default branch** (`origin/main` and so on). If the remote cannot be fetched, it tells you why and asks whether to start from the local branch instead.
- Before deletion, it tells you about the **local-only files** (such as `.env`) that exist only in this worktree.
- Before deleting, it takes a **snapshot** (including uncommitted changes and new files, excluding files matched by ignore rules).
- If the project has `.aplus/worktree-setup.sh` or `.aplus/verify.json`, then before the first run it shows the path and the full content and asks you to **Run** or **Skip**. Content you have not allowed is not run by automatic verification, so when the notice appears, run **Verify changes** once yourself to allow it.

**Open the worktree list**

1. In a project conversation, open **Project tools (⋮)** → **Git actions** (in a worktree conversation, the item shows the branch name and `·WT` on its right).
2. Click **Worktrees…**. You can also open it directly with **Manage worktrees** in the branch menu above the composer.

<img src="assets/en/git-actions-dialog.png" alt="Git actions window (worktree conversation) — Pull, Push, Apply local main, Switch branch… and Worktrees… buttons, Push & PR, Merge and Remove, the commit message box, and the pull request list" />

In the Git actions window, the progress and result of **Pull** and **Push** appear right below the button you clicked, and you open the **PR list** by clicking its button. It shows the branch in use and the worktree's **base branch** separately, and the items for adding files to the next commit or making a commit are under **More actions**.
3. The worktree window is split into a **Managed** tab for worktrees Saycode created and an **External** tab for bringing in (adopting) worktrees created outside the app. Click a branch name to confirm switching while keeping the list. At the top there are the **Refresh / Clean up old worktrees / Snapshot archive** buttons, and each row has path-copy, pull, push and editor icons, **New chat in this worktree**, and delete (trash). The worktree used by a conversation that is open is marked "An active session is using this worktree. You can delete it after cleaning up the session." and cannot be deleted. If there is nothing to clean up in bulk, "There are no old worktrees to clean up." appears.

<img src="assets/en/worktree-manager.png" alt="Worktree window (v0.1.91 screen; it now has the Managed and External tabs) — the Refresh, Clean up old worktrees and Snapshot archive buttons and a worktree row (path, New chat in this worktree, delete) with the notice that an active session is using it" />

**Bring back a deleted worktree**

1. In the worktree window, open **Snapshot archive**.
2. Click **Restore** on the row you want to bring back. The worktree is recreated at its original path, including uncommitted changes.

<img src="assets/en/worktree-snapshots.png" alt="Snapshot archive — the empty state 'No snapshots saved.' and the notice about the 30-day, 50-snapshot retention" />

> [!NOTE]
> Snapshots are deleted, oldest first, once they are older than 30 days or there are more than 50. Windows machines do not create snapshots yet.

### 11.7 File checkpoints and commits

**File checkpoints** — This feature records the files the AI changed at each point in time so you can roll them back. It also works in a folder without Git, or in a conversation that does not use a worktree (macOS and Linux machines).

1. In a new conversation, open **⋯** (**Additional conversation options**) → **File checkpoints** and turn on the switch. Once it is on, a shield icon appears at the far right of the upper row of the composer.
2. During the conversation, click that icon to expand the checkpoint list, click **Preview** for the point you want to roll back to to see a per-file comparison, check **I reviewed the file changes in this preview**, and click **Restore file state**.
3. You can also roll back to just before you sent a message: hover over your message and click the **clock icon** that appears (or right-click → **Restore files to this point**). After rolling back, **Reapply** brings things back as they were.

<img src="assets/en/restore-points-toggle.png" alt="File checkpoints window — the File checkpoints switch (shown off) with the description 'Records file state at every turn so you can restore it.'" />

> [!NOTE]
> [Signed in] In Personal use, the switch is off and disabled, with the reason "Unavailable in personal use." The restore screens in steps 2 and 3 are written from the release notes for signed-in accounts.

**Commit** — In the branch name button above the composer (or **Project tools (⋮)** → **Git actions**), click **Stage all changes** → type a **Commit message** → click **Commit**. A "Committed" notice appears. In a worktree conversation you can also use **Commit now** in the **Work completion** menu, and you can commit right away below the list in the **Diff** tab too ([8.3](#83-the-diff-tab)). If you turn on AI generation in the settings (**Development automation**), a button that has the AI write the message appears.

<img src="assets/en/commit-dialog.png" alt="Commit area of the Git actions window — 1 staged file (index.html), the commit message box and the Commit button" />

### 11.8 Deploying

> [!NOTE]
> **Requirements**: [Signed in] The **Deploy** button appears in the header only in conversations of a cloud project you own that meets the deployment conditions (a Build project started from planning, with a saved plan). In Personal use there is no **Deploy** item anywhere. **Production deployment** needs your organization's permission, the server settings, and a test deployment that has passed first. A project with no remote repository, or one that does not use Git, deploys "the current project files on this PC" as they are (shown in the advanced settings), and apps you have already deployed are managed in project settings → **Deploy repository**.

Put a project you have checked in the preview online as a **test** or **production** deployment.

1. In the project conversation header, click the **Deploy** button to the left of the more (⋮) button on the right.
2. Choose **Test deployment** or **Production deployment**.
3. If a deployment already exists, open **Deployment options** and choose **Update existing deployment** (refreshes the same address) or **Create new deployment** (puts it on a separate address). If a warning appears that existing data will be overwritten, read it to the end and confirm.
4. While it runs you see the build log, and when it finishes the service address and a copy button appear.

Problems left over from the code check before deployment can be handed to the AI with **Ask AI to fix**, and for errors you cannot solve yourself, ask for support with **Request review**. Deployment keeps going even if you close the window, and if the result is late, reopen the window and click **Check status again**.

---
## 12. Work board

**Lay out every conversation of every project as kanban and direct several AIs at once.** When several conversations run at the same time, it is a good way to find "the ones waiting for my answer" first.

> [!NOTE]
> **Requirements**: [Developer] It is a developer menu, so it is **hidden** at first. Turn on profile menu → **Developer feature settings** → **Show Work board menu** and **Work board** appears on the icon rail on the left. Even if you do not turn it on, you can open it with the shortcut **⌘⇧A** or **Open work board** inside the status button in the top bar that shows conversations that are running or awaiting input (it disappears if your organization turns the Work board off). With a window about 1440px wide and the list sidebar open, all six columns up to **PR Merged** fit on one screen, and if it is narrower you scroll sideways. The board, filters and prerequisites also work in Personal use.

<img src="assets/en/agent-board.png" alt="Work board — six columns: Awaiting input, Responding, Idle, In review, Done and PR Merged, with cards in them, the Unarchive button on the card in the Done column, the search box and the Filter button" />

### 12.1 What the columns mean

| Column | Meaning |
|---|---|
| **Awaiting input** | Conversations that need an answer to a question or permission — the first place to look |
| **Responding** | Working right now. Dropping a card here sends an instruction |
| **Idle** | Waiting for the next instruction |
| **In review** | Dropping a card here requests a review |
| **Done** | Dropping a card here moves the conversation to done |
| **PR Merged** | Conversations that ended because the PR was merged |

A card shows the project, title, AI and elapsed time, and for a worktree conversation also the branch name. A card waiting for a question carries a preview of the question. Click a card title to open **Recent conversation** (the latest user request and the latest agent response) on the right, where you can click **Go to chat**. The search box at the top right filters by title or prompt.

Drag a card into another column and, depending on the column, the following opens.

- **In review** — the **Request a review** window. The model (**Auto** by default) and default text are filled in; edit them and click **Request review**.
- **Done** — an "Archive this session?" confirmation window. Click **Archive** and the conversation is archived.

<img src="assets/en/agent-board.gif" alt="Dragging a card into the In review column on the Work board opens the Request a review window (closed with Cancel)" />

### 12.2 Filters and prerequisites

1. Click **Filter** to choose **Machines**, **Hide conversations created by automation** and **PR status** (No PR · PR open · PR merged). The button changes to **Filters applied: N**, and the X next to it (**Clear filters**) clears them all.
2. **Prerequisites**: Click the title of the card that comes later to open **Recent conversation**, pick the card that must finish first in **Choose a card** under **Prerequisites**, and click **Add**. The prerequisite card shows as a row with a **Not done** chip, and you remove it with the X. The later card gets a `Prereqs 0/1` badge, and it does not start until every prerequisite is done or its PR is merged. An Autopilot card sends its instruction automatically as soon as the prerequisites finish.

<img src="assets/en/agent-board-filter.png" alt="Work board filter popover — choosing Machines, Hide conversations created by automation and PR status (No PR checked), with the Filters applied: 1 indicator" />

<img src="assets/en/board-dependency.png" alt="Recent conversation panel in the card details — the latest user request, one prerequisite card (Not done) in the Prerequisites section with Choose a card and Add, and the Go to chat button" />

### 12.3 Card tools

| Button | What it does |
|---|---|
| **Commit & PR** (paper airplane) | Requests PR creation on a worktree card (the same action as **Commit & PR** in Work completion). |
| **Autopilot** | When the AI's work ends, it reviews, and if there are no findings of medium or higher and each requirement has evidence (test results, files, commits), it proceeds automatically through Commit & PR. If the same blocker repeats 3 times, it stops and waits for an answer. The arrow beside it also offers **Run with independent review**. It can be used **only on worktree cards**; a card that is not a worktree, or where organization policy turns it off, shows only a dimmed lightning icon, with the reason in a tooltip. |
| **PR watch** | On a card with an open PR, it directs CI failure fixes, review-bot fixes and conflict resolution on your behalf and notifies you when it can be merged (it does not merge). It needs a GitHub connection and a `gh` login, so it could not be checked on the Personal use screen. |
| **Verify changes** | Runs the build, test and run recipes in that conversation's worktree (or the project folder if there is none). One of the `package.json` scripts, a Makefile or `.aplus/verify.json` must exist; if none does, the card shows "Verification failed — No recipe to run." If the content is new to you, a confirmation window appears before it runs ([11.6](#116-worktree-safety-net)). |

> [!TIP]
> If you see the **"N conversations are waiting on the same permission"** card at the very top, you can handle them all at once with **Allow all (N)** or **Deny all** ([14.2](#142-handle-approval-cards)).

> [!TIP]
> **PR watch** can also be turned on for one conversation. Click the PR button above the composer (`+N`) to open the list of linked PRs, then click **⋮** at the end of the PR row → **Start watching** or **Stop watching**. While it is on, one running Saycode Desktop takes charge of that PR and, when a CI failure, conflict or review-bot finding appears, sends a follow-up instruction when the conversation is idle. The GitHub CLI on the machine must be able to read that repository.

> [!NOTE]
> Conversations you finished with **Archive & Done** remain as cards in the **Done** column, and the card's **Unarchive** brings it back to the **Idle** column without a confirmation so you can continue it (the "Session reopened." notice appears). You can also **Unarchive** from the conversation archive in settings. Conversations whose PR was merged move to the **PR Merged** column.

### 12.4 Saybot (experimental)

[Developer] An experimental feature for handing work to **Saybot** bots that have their own to-do list and memory (the old name was **Bots**). It is different from messenger bots such as Slack bots.

1. Turn on profile menu → **Developer feature settings** → **Show Saybot (experimental)**. **Saybot** appears on the icon rail on the left.
2. Click **Saybot** on the rail and the bot list opens in the list sidebar and the **Overview** opens in the main area. Click **Add a bot** (+) to the right of the list title and choose **New bot…** / **From a template…** (Customer support, Release notes, Ops check, Blank bot) / **Turn a project into a bot…**. **Find bots again** at the bottom of the menu looks for the bots on your machine again. A bot is a project with a folder and `SOUL.md` and `MEMORY.md`; when you create one, its Home conversation opens and the bot starts by asking you one question. If there is no bot yet, **From a template…** and **New bot** buttons appear at the top of the overview.
3. Click a bot row to open its Home conversation together with the **Saybot** tab in the work panel (you can also choose **Saybot** from the work panel's More menu). To-dos are grouped into **Waiting on you · In progress · Planned · Snoozed · Stale · Closed**; in a to-do's details, click **Hand to the bot** or **Hand over in a worktree** (for a Git repository).
4. To hand over work from another conversation, click the conversation's ⋮ → **Hand to a bot…**, or choose a bot from the **Saybot** group under `@` in the composer.

**Overview** — The work of all your bots comes together in one place. **Waiting on you** (work where a bot waits for your answer), **In progress** (running work and the next schedules) and **Recently completed** appear as sections (the sections show even when there is no activity), and clicking a row opens that conversation or to-do. If there are many requests, click **View N more requests**. To come back from a bot's screen, click the **Overview** button.

- When a bot asks a question, click a chip on the card to answer right away (there is also **Type an answer**). With several questions, **Send answered only** sends just some of them. If the bot takes a question back, the question card is folded and shows **Withdrawn · reason**.
- In the **Schedules** group of the Saybot tab, hand over recurring work with **Ask**. From a schedule row you can pause, resume, run now and delete (**Delete** in the confirmation window). Click **Edit** (the pencil) to open the **Edit schedule** window, where you change the **Task**, the repeat (daily, weekly, once or interval) and time, and the **Schedule name**, then click **Save**. The conversation where results build up and the messenger notification settings stay as they are. A repeat the machine does not support or a time that has already passed is not saved and the reason is shown, and if saving fails, what you typed stays.
- When a bot that works with Claude hits a usage limit, the bot row and the top of the Saybot tab show an orange note such as **Usage limit · resets at 18:00** with the time it frees up, and the row is dimmed.
- A conversation that has been quiet for more than 2 minutes after all the work you handed over is done or canceled is **archived automatically** (with an undo notice, and you can reopen it from the archive). Home conversations, open conversations, and conversations that are responding, awaiting input or failed are not archived automatically. This is separate from the auto-archive in [10.6](#106-the-conversation-archive-and-auto-archive).
- With **Show Saybot** on, when you connect a new Gmail account, a **Gmail Bot** that takes care of that mailbox is created automatically ([16.1](#161-the-integrationsextensions-screen)). If the machine is offline you see a **Preparing** status in the list, and when there are several accounts they are told apart by the address under the name.
- Bot projects are not listed separately in the Project list. Expand a bot row in the Saybot list with the arrow on its right and click **New conversation** or **Open the project**.
- In a to-do's details, move between the items waiting on you with **⌥⌘↓ / ⌥⌘↑**.

---
## 13. Schedules

**Hand work to the AI at set times.** For example: "Summarize yesterday's PRs for me every day at 9 a.m."

> [!NOTE]
> **Requirements**: **Schedules** on the icon rail is visible to everyone, but [Signed in] **you must sign in to a cloud account to create and manage schedules**. At the scheduled time, **the machine must be on and connected to an AI**. If your organization turns schedules off, the Schedules screen shows "Your organization has turned schedules off." When you click **Schedules** on the rail, a start screen with example new tasks opens, and the list of schedules appears next to it in the list sidebar.

In Personal use, the **Scheduled tasks** screen shows only the notice "Sign in with a cloud account to manage Chat schedules.", two examples (**Daily work summary** and **Email review**) and a **Login** button. The explanations below assume a signed-in account.

<img src="assets/en/schedule-guest-empty.png" alt="The Scheduled tasks screen in Personal use (v0.1.91 screen — a schedule list sidebar now also appears on the left) — the notice to sign in with a cloud account, two example cards (Daily work summary, Email review) and a blue Login button" />

### 13.1 Create a new scheduled task

1. Click **Schedules** on the icon rail, then click **+** (**New task**) to the right of the list title on the left. If there are no schedules yet, you can also start from the examples on the start screen.
2. In **Instructions**, write what the AI should do.
3. Choose **Repeat**.
   - **Every day** — Runs at a set time.
   - **Every week** — Choose one or more weekday buttons and set the time.
   - **Once** — Set a date and time (a time in the past cannot be saved).
   - For the interval option (**At intervals**), click **Schedule and start** to request the first run, and it repeats at the same interval (15 minutes or more).
4. Check the **time zone** shown next to the time. For example `Daily at 09:00 · Korea Standard Time` and below it `Next run in your time (Korea Standard Time): …`. Change the time zone in **Advanced → Time zone**. The default date of a **Once** schedule appears after the time zone of the chosen clock is checked, and if the time zone of the machine that will run it cannot be found, a **Retry time zone** button appears. A date you typed yourself stays even if you change the machine or the clock.
5. Click **Schedule task**.

### 13.2 Advanced options

Expand **Advanced** and you can change the following.

- The **Task name**, the conversation to link, the **Task computer** to run on, and the **AI** to use (a new Chat uses the AI and model you last selected)
- **Send result** — When the schedule finishes, the first part of the answer (up to 1,500 characters) is sent to your paired **Telegram or Slack** personal conversation. For Slack you can also send it to a chosen **Slack channel**, not only to a personal conversation (see below).
- **Failure alert** — Get a one-line failure reason in the same place or in a different conversation. Both start out as *Off*.
- **Add code task** — Run a Node.js script on a schedule.
- **Missed runs** — What happens when the machine was off, asleep or disconnected and missed the scheduled time.
  - **Default** — It does not run, and the run history records it as missed.
  - **Run once when back** — After the machine reconnects, only the most recent of the missed runs is run late (within 8 days).
  - **Skip** — It does not run, even if the default behavior changes later.

**Receive in a Slack channel** [Signed in] — In **Advanced → Send result** (or **Failure alert**), choose a channel among the Slack items and save. When you choose a channel, the notice "Everyone in the chosen Slack channel can see the results." appears, so check that the channel is fine to share with. The list shows only channels where the person who connected has @mentioned the bot and that are not shared with another company. If the channel is missing, invite the bot to that channel, @mention it once and reopen the schedule edit screen. If an id shows instead of the channel name, add the `channels:read` and `groups:read` permissions to the Slack app and reinstall it. The app sends the result for you, so the AI does not stop to wait for a Slack send approval while the schedule runs.

> [!NOTE]
> Messenger delivery works with a [Signed in] account that has a messenger channel connected ([16.3](#163-messenger-channels)), and Discord cannot be selected yet. Schedules that run on a company's shared or dedicated PC cannot send results to a messenger yet. On a machine that does not support **Missed runs**, the choice is locked and an update notice appears.

### 13.3 Check and manage schedules

- Schedule results **build up as regular conversations** and are summarized in notification cards.
- The schedule list is grouped by run status, in this order: **Running schedules**, **Waiting schedules**, **Paused schedules** and **Ended schedules**. Click a schedule's title and the conversation linked to it opens on the right.
- See the **Scheduled task details** (the full request, repeat pattern, status and machine) with the **Scheduled task details** icon on each row, the summary button in the middle of a linked conversation's header, or the conversation's ⋮ → **Scheduled tasks**. In a schedule row's **More options**, choose **Run history · Edit · Pause · Delete**.
- If the first run request cannot be confirmed after a schedule is saved, you see "The schedule is saved, but the first run request could not be confirmed. Check its run history in schedule details."
- If a project has only automated (scheduled) conversations and they are hidden in the project list, a **Show automated chats** button appears when you expand the project. Click it to show the scheduled conversations, and hide them again with **Hide automated chats**.
- A **Once** schedule whose time has passed can run again at a new time with **Schedule again**. A missed Once schedule does not run by default, but if you choose **Run once when back** under **Missed runs**, it runs once after the machine is back.
- In the run history, missed runs are shown like `Missed ×3 · The work PC did not run it at the scheduled time`, and a run that started more than 5 minutes late is shown as **Ran late**. For failed or cancelled runs, the **cause** appears instead of "Run failed", for example "Not run — a connector needs you to sign in".
- You can manage them by just asking, too. In Chat, say *"Check the connection status every 15 minutes"*, *"Stop this schedule"* or *"Restart this schedule"* (the minimum interval is 15 minutes).

> [!NOTE]
> A schedule made on the web with a **fresh AI context each run** also shows in the app, with `Isolated` next to its status. In the app you can change the instructions, name, repeat, missed runs, send result, pause, delete and **Run now**; the AI context mode, reference material, AI and model can be changed only on the web.

> [!TIP]
> To pause all schedules at once, turn on **My settings** → **General** → **Security** → **Global pause (block new automatic actions)** ([14.6](#146-global-pause-and-organization-policy)).

---
## 14. Permissions, approvals and security

**Before the AI does something risky on your computer, you approve it, and if you like you can set rules in advance.** This chapter explains everything in order, from approval cards to security settings.

### 14.1 Where is your data stored?

In **Personal use**, conversations, projects and results are all stored **only on this PC** (AI responses are exchanged with the AI service you connected). When you **sign in**, they are stored in your account (organization), and encrypted data can be opened only on trusted devices. Sign-ins and cookies in the in-app browser are cleared when you log out or switch accounts or organizations. If you want the AI to type a site's login for you, do not write the password in the conversation; save it in the [Login vault](#147-login-vault).

### 14.2 Handle approval cards

When the AI is about to run a command, write a file, use the network or use an MCP tool, an **approval card** appears in the conversation.

1. Check the card's content and click **Allow** or **Deny**. If the card has **Allow in this conversation**, it is allowed only in that conversation. With the keyboard, **Enter (allow once)** / **Esc (deny)**. Press them after clicking outside the input box; they do not work while you are typing a message. If you do not want this, turn off the **Answer permission requests with Enter and Esc** switch above the search box in **My settings** → **Shortcuts**.
2. If something may be risky — deleting, admin rights, remote code execution, a force push, access to a password file — the card carries **Needs a careful look** with the reason. Such cards are not allowed right away with Enter, and the Allow button changes to **May be risky — allow anyway**, so you have to click once more.
3. To deny and tell the AI to do something else, expand **No, do this instead**, write what to do and click **Deny and send** (or press Enter) (Claude conversations). The request is denied, and the AI changes direction as you instructed within the same response. If the field is empty, it is just a denial.
4. When several conversations wait on the **same permission**, they are grouped at the top of the notification center or the Work board into an **"N conversations are waiting on the same permission"** card. Expand the requests to check them and click **Allow all (N)** or **Deny all**. To check each individually, use **Show each**. Questions, plan approvals, folder-access requests and requests that hit a risk rule are not grouped; you answer them one at a time in their own conversation.
5. The cards of Claude and Codex conversations have an **Allow all in this chat** button. Unlike **Allow in this conversation**, which allows only the same kind of request, it allows this request and then **goes ahead without asking for later tool runs in that conversation too**, and it also allows the other permission requests that were already waiting. Writing something like "don't ask, just go ahead" or "allow everything" in the composer turns it on too. While it is on, **This chat runs without asking** and **Turn off** appear above the composer, and typing "ask me again" also turns it off. Questions, plan approvals, folder-access requests and organization tool-policy requests still have to be answered by you after you turn it on. When you restart the app it is off in every conversation, and if your organization settings set a ceiling on permissions, it cannot be used, with the notice "Your organization’s settings don’t allow “allow all” in this chat…". It is safer not to leave it on in a conversation that involves important files or accounts.

**Check long commands to the end.** A card shows a command up to 600 characters and 12 lines, and if it is longer, it shortens the middle to `⟨…+N⟩`. Open the whole thing with **Show all (N characters)** under the card. Values such as passwords and `TOKEN` are hidden as `[redacted]`. In places that cannot show the whole command, such as the floating approval panel or OS notifications, only **Deny** appears without **Allow**, so open the card in the app to check it.

**A record of who allowed it is kept.** On a tool row whose approval is finished, the one who decided (**User**, **AI review** or **Runtime**), the decision and the time are shown, for example `… · User · Allowed · just now`. Calls handled automatically by [AI review](#145-handle-permission-requests-with-ai-review) or by an **Allow in this conversation** rule are marked **Auto-allowed** / **Auto-denied**, and hovering over the badge shows the reason. A call handled in a conversation where you turned on **Allow all in this chat** carries "Allowed without asking because this chat allows all."

### 14.3 Notifications and the floating approval panel

Set these in **My settings** → **General** → **Notifications**. The table below is in on-screen order from top to bottom, and the lower items need scrolling to see.

<img src="assets/en/settings-notifications.png" alt="My settings → Notifications (upper part) — Desktop notifications with Show notifications (Always), the Mobile completion push switch, and the Notification sounds switches (Input request sound, Turn completed sound, Mute all notification sounds)" />

| Item | Description |
|---|---|
| **Show notifications** | Choose how finished work and input requests are announced as OS notifications from **Always / Only when the app is not in focus / Off** (default **Always**). A conversation that is visible on screen does not pop up a notification. On macOS you can allow or deny permissions straight from the notification, or reply to a finished conversation. Use **Send test notification** in the same desktop notification area to check that notifications arrive; the result appears next to the button. |
| **Mobile completion push** | Get a push on your phone when work finishes ([Chapter 17](#17-machines-and-mobile), on by default). |
| Notification sounds | **Input request sound** (on by default — when a question, permission or plan approval is waiting, and it plays even if you are looking at that conversation), **Turn completed sound** (off by default), **Mute all notification sounds**. Sound plays only on macOS. |
| **Show suggestions while typing** | Based on what you type in the Chat input, shows suggestions for creating a schedule, using a skill or connecting a connector above the input (on by default). |
| **Show AI provider outage notices** | On by default. When an outage is posted on the official Claude or Codex status page, a notice appears in the sidebar. It checks only the public status pages every 5 minutes and sends no account information. |
| **Confirm before quitting** | On by default. If a conversation is responding, a scheduled task is running or a worktree is being prepared, it asks before you quit. |
| **Show icon in the menu bar** (macOS) | Off by default. When on, even with every window closed, you can see the runner status and the number of conversations that need checking in the menu bar, and open the app, restart the runner or quit. |
| **Computer use indicator** | On by default. While the AI is operating this computer's screen or input, it shows a border around every screen edge and which conversation is using it. Even if you turn the indicator off, pressing **Esc** stops the operation. |
| **Floating approval panel** | Off by default. When on, pending approvals and questions from every conversation gather as cards in a small panel above other windows. You can allow, deny or answer right away without bringing the main window forward, and the panel hides when there are no requests. A permission card has the same **Allow all in this chat** button as in the app ([14.2](#142-handle-approval-cards)). Plan approval is opened in the app. |

**Notice pop-ups** appear at the top of the screen as a pill shape, and the color differs by type. Click **More** and the cause, wait limit, how to stop, sent time, conversation ID and app version appear, and you can **Copy** them.

<img src="assets/en/b-notice-pill-detail.png" alt="An expanded notice pop-up — a red pill saying the AI has not started answering yet, with rows for Cause, Wait limit, To stop, Sent, Conversation ID, Occurred and App version" width="480" />

### 14.4 AI tool rules

Under **My settings** → **General** → **Security** → **AI tool rules**, set in advance the rules applied just before the AI operates the computer screen or uses MCP tools. The Saycode runtime on this PC applies the rules.

1. Turn on the **Ask before write tools too** switch, and write MCP tools such as create and update also ask for confirmation (tools that send, delete or pay always ask).
2. In **My app rules**, enter an app identifier (a macOS bundle ID, for example `com.apple.Terminal`, or a Windows executable name, for example `cmd.exe`), choose one of **Ask · Block · Allow**, and click **Add**. The default is **Ask**. Expand **What the AI may do in each kind of app** to see the range for each kind.
3. Under **MCP tools**, when you open a conversation, that conversation's MCP servers appear here, and for each server you choose **Default · Ask · Block · Allow**.
4. Apps and tools you chose **Allow in this conversation** for are gathered under **Apps and tools allowed in this conversation**, and they ask again when the conversation ends or after 30 minutes. You can withdraw them early with **Take back**.

> [!NOTE]
> Rules apply from the next tool call. Even if you set **Allow**, actions beyond what the app kind allows and risky actions such as deleting or paying are confirmed every time.

**Tool policy check card** — When a protected session tries to use Chrome, an external MCP or an installed CLI, a card with the target and arguments appears. Choose **Allow once** or **Allow same scope in this conversation** (which applies only to the same target and arguments).

**Chrome approval card** — When the AI tries to use the Chrome you connected with [Browser control](#165-browser-control), the card first shows the requested action, the Chrome profile and the site, and you see the full address and the **Raw request** under **Details**. On machines that support it, the card shows **Always allow**. Click it and viewing tabs, reading, scrolling and navigating are allowed without asking even in new conversations or after a restart (typing and clicking are still confirmed separately), and the card shows **Browsing always allowed**. Go back with **Turn off Always allow**.

### 14.5 Handle permission requests with AI review

If clicking approval cards one by one is a chore, turn on **My settings** → **Develop** → **Development automation** → **Handle permission requests with AI review**. A low-cost AI allows or denies against the project's guidelines (AGENTS.md, CLAUDE.md) and your own guidelines, and hands only the requests it could not judge to you (the verdict is left in the conversation as one line).

- **It is off by default** and applies only to Claude and Codex project conversations you created.
- High-risk requests such as deleting the root, sudo, force pushes and credential files, and review failures or reviews that take more than 1 minute, are **never allowed automatically** and are left for you to check.
- To allow a denied request just once, send `/approve` in that conversation and click **Allow once**.

On the same screen you also set **Stopping a response also stops its child conversations** (on by default), **Automatically continue work cut off by sleep or an app restart**, session event webhooks and more.

### 14.6 Global pause and organization policy

**My settings** → **General** → **Security** has the following. This **Security** group is separate from the **Account** group, and the same group has the **Two-step security**, **Browser approval**, **Login vault** and **Recovery key** menus too ([14.7](#147-login-vault), [14.8](#148-two-step-security-recovery-key-and-browser-approval)).

<img src="assets/en/settings-security.png" alt="My settings → Security (v0.1.91 screen — now it sits under the title 'Protection in this app', and the Two-step security, Browser approval, Login vault and Recovery key menus are separate under the Security group) — Global pause (block new automatic actions), Send anonymous usage statistics, and AI tool rules (Ask before write tools too, What the AI may do in each kind of app, My app rules)" />

- **Change password · Security and recovery** [Signed in] — At the top of the screen, change your password, and if encrypted data is locked, unlock it with the recovery key you saved ([14.8](#148-two-step-security-recovery-key-and-browser-approval)).
- **Global pause (block new automatic actions)** — When on, scheduled tasks, automatic GitHub runs and the next steps on the Work board do not start. When off, they continue, and **conversations already in progress are not stopped.** Only this app's automatic actions stop; tasks you run separately on the machine continue. It is available in Personal use too (off by default).
- **Send anonymous usage statistics** — Sends only minimal information such as whether features are used and the app version, and does not collect chat or code content (on by default).
- **Organization policy** [Organization] — See the limits set by organization admins (allowed models, tool rules and so on). You cannot change them here, and owners and admins change them in the web admin console.
- **Trusted devices** [Signed in] — It used to be on this screen, but it is now inside the **Browser approval** menu. Revoke devices you do not recognize there ([14.8](#148-two-step-security-recovery-key-and-browser-approval)).

In Personal use, **Organization policy** and the sign-in-only items do not appear.

### 14.7 Login vault

[Signed in] This keeps a site's username and password **encrypted on this PC**, and when the AI meets a login screen during a web task, it lets the AI type them for you **after you allow it**. **The AI never receives the username or password**; it gets only the result that typing is done. A saved password cannot be shown or copied on screen later.

> [!NOTE]
> **Requirements**: Desktop only, and available only in a signed-in account (macOS and Windows). AI requests are accepted only **on your personal PC or a dedicated PC assigned to you**, and not on an organization's shared PC or someone else's PC. This PC must be registered as a machine, and in Personal use (a local account) you cannot receive AI login requests. Saved logins are used in [Say Browser](#95-say-browser) and [Ego Lite](#162-install-extensions); on Windows, for now only in Say Browser, and Ego Lite only on macOS.

**Save an entry** — Open **My settings → General → Security → Login vault**.

1. Click **Add login**.
2. Enter the **Name**, **Login page address** (one per line, up to 5, `https` only — localhost is the exception), **Username** and **Password**. Fill in **Return address after login (optional)** and **Allowed client IDs (optional)** only when the login page and the service site differ, as with single sign-on.
3. Click **Save**. Manage entries with **Edit** and **Delete**, and **Delete all** at the bottom. When you edit, leave the password field empty to keep the current password.

Turn off the **Accept login requests from AI** switch to stop receiving AI requests (saved entries stay as they are). While it is on, every AI conversation on this PC can see the entry names and sites.

**When the AI asks to sign in** — A card **Enter the login for {name}?** appears in the conversation. Check the **Page**, **Sends to**, **Returns to after login** and the time left, and click **Allow** or **Deny**. The request expires after about 2 minutes. If you allow it, Saycode types directly into the login form of the login page you registered and right away presses the button shown on the card (for example 'Login'). If a captcha or two-step verification appears, handle it yourself.

- **New site** — For a site not in the vault, the card title changes to **Save a new login for {domain} and sign in?** with the warning "This site is not in your vault yet. Check the address before you type." The name and login page address are filled in, so check that the domain is right, enter the username and password and click **Save and sign in**; it is saved in the vault and signs in right away.
- **Sign in without asking** — If you turn on **Don't ask again for this site** (off by default) and allow, then on the same page and the same login form it types without a card and leaves only an info line in the conversation. It does this at most 3 times in 10 minutes per entry. To undo it, click **Ask next time** on the info line or on the vault entry.
- **Login failure warning** — If the login screen is still there after typing, "sign in without asking" stops for that site, and the next card and the vault entry carry the warning "Last time this login was typed, the login screen stayed…". If the password changed, **Edit** the entry in the vault from the card's link or in settings. You change passwords only in settings.
- **Recent AI requests** — Under the settings screen you see, with the reason, requests that ended without an approval card, signed in without asking, or ran while the browser was not answering. They disappear when you close the app.

> [!WARNING]
> Programs running with the same user rights on this PC (including commands the AI runs) can read the value from the page right after it is typed. This is a safeguard against accidental leaks and does not stop malicious programs. Always check the domain on the save card for a new site yourself.

### 14.8 Two-step security, recovery key and browser approval

[Signed in] Three menus in **My settings → General → Security** protect your account sign-in and encrypted data. These menus appear only in signed-in accounts.

**Two-step security** — Register a way to confirm once more besides your password when you sign in. Once registered, sign-in asks for the 6-digit code of an authenticator app or a passkey. **Registered methods** shows the **Passkey** and **Authenticator app** badges, and clicking a passkey badge shows **Registered** and **Last authentication**.

- **Add passkey** — Registers a supported authenticator as a passkey. The in-app registration window does not support passkeys stored on the Mac. If registration cannot start, a notice appears, and you can cancel the macOS registration window with the close button at the top left.
- **Add authenticator app** — Uses the 6-digit code of an app such as Google Authenticator or Apple's Passwords app. ① Enter your current sign-in password. ② Scan the QR code with the app (if you cannot scan it, expand **I cannot scan the QR code** and type the key). ③ Enter the new 6-digit code from the app (pasting works too) and click **Verify code**. ④ On the **Save recovery codes** screen, save them somewhere safe, for example with **Copy codes**, and click **I saved the codes**. These are the codes you sign in with when you cannot use your verification methods, so be sure to keep them. You can cancel during registration.

**Recovery key** — Check or reissue the **Conversation recovery key** used to encrypt conversations (it shows on accounts that use conversation encryption). The status at the top is one of **Conversation encryption needs setup** · **Saved key needs verification** · **Recovery key verified**. To manage the recovery key you enter your sign-in password once.

- **Verify your saved key** — Enter the recovery key you saved and click **Verify key**. If it is right, a "Your saved key is verified." window appears and the status gets a check mark.
- **Get a new key** — Confirming makes **your previous recovery key unusable.** Copy the new key, keep it somewhere safe, enter the same key again and click **Apply new recovery key**. If extra verification is needed, enter the 6-digit code from your authenticator app in the **Confirm recovery key change** window. To receive the recovery key by email, check the address in the window before sending.

**Browser approval** — When you sign in to the same account in another browser or on another device, you approve that request on this desktop, which is already approved. At the top you see **Browser approval complete** or **Browser approval needed**, and if it cannot be checked, click **Check again**.

- To approve a new browser, sign in to the same account in that browser. The approval request then appears on this screen. Compare the **Verification code** shown on both screens, and if they match, click **Approve device** (with no request you see "No approval requests are pending."). The same code stays even if you switch settings tabs.
- **Trusted devices** — The list of devices that can open encrypted data. The **Current desktop** and **Other device** entries appear with when they were added and last used. Click **Revoke trusted device** for a device you do not recognize. Before you can revoke, you must verify your saved key in the **Recovery key** menu ("Verify your saved key under Recovery key to release a trusted device."), and if the server asks for extra verification, enter your current password and the 6-digit code from your authenticator app. If the list cannot be read, click **Retry device list**.
- When this desktop itself needs approval, click **Request device approval** to show a QR code, scan it on an already approved device to get it approved, and then click **Check approval**.

---
## 15. Memory, lessons and the system prompt

**Have the AI remember your way of working, build up what it learned in a project as lessons, and set the default instructions it always follows.**

### 15.1 System prompt — default instructions it always follows

Set it in **My settings** → **General** → **System Prompt**.

<img src="assets/en/settings-system-prompt.png" alt="My settings → System Prompt (v0.1.91 screen; Saycode default instructions are now at the top) — the preset chips and the Instructions field under My instructions, and the Saycode default instructions switch (off)" />

1. The **Saycode default instructions** switch at the top (**Use default behavioral instructions provided by Saycode**) turns the default instructions Saycode provides on and off as a whole. In Personal use it is **off** at first (previously you set this in the **Saycode instructions** step of Getting started). Your own instructions, the project instructions and the skills you installed stay in effect whether this switch is on or off. [Organization] In an organization account it starts **on** unless the admin has set otherwise, and members cannot change it. In an organization where the admin allows personal settings, a member who has not chosen yet starts with the organization's value and can change it; if it is not allowed, the switch and the detail items are locked and a notice starting with "Your organization admin manages this setting." appears.
2. Expand **Default instruction details** and you can choose item by item — Child Agent calls, internal task delegation, inline result previews, the **Saycode usage guide**, browser and computer-use confirmation (if a browser action fails 4 times in the same step, the AI stops and tells you), the plan-first workflow, **Document work guide**, commit credit, plain explanations and request scope, consistent work procedures, **Conversation language**, **Work completion report** (tells you separately which of code writing, automated tests, real connections and the deployment environment it verified), **Failure guidance format** (explains what works, what does not and what to do now using the real screen names), [Organization] **Check organization skills first** (looks for organization skills first when asked to integrate with in-house systems) and more. The detail items also follow the switch at the top.
3. Below that, write the instructions the AI should always follow in the **Instructions** field under **My instructions** and click **Save**. (**Reset** clears the field.) If you close without saving, it asks whether to keep editing or discard the changes.
4. Presets such as **TypeScript**, **Tailwind**, **Korean**, **Minimal** and **Full stack** are saved the moment you click them (if you have instructions in progress, it asks before applying).

> [!NOTE]
> With the **Conversation language** instruction on, the AI replies in the language you selected for the app (unless you ask for another language). If you write a language directly in the system prompt, that wins, and if you turn this instruction off, the AI does not match your language.

> [!TIP]
> With the **Saycode usage guide** on, when you ask a how-to question such as "Where do I turn this on?", the AI answers with in-app guidance and gives you a link to the settings screen.

### 15.2 Personalize my chats

[Signed in] Under **My settings** → **General** → **Personal memory**, turn on **Use this in my personal chats**, write information about yourself that the AI should know (your role, preferred tone and so on) and **Save**. It is used **only in Chat** and not in project conversations. This menu does not appear in Personal use.

### 15.3 Lessons — build up what you learn in a project

When the AI proposes a method it confirmed while working (for example "This project runs tests with this command") as a **lesson candidate**, a **Lesson candidate** approval card appears under that answer.

1. Read the card's proposal.
2. If you **Approve**, that lesson is used in later conversations of the same project. If you **Reject**, it is discarded.
3. A proposal to rewrite an existing lesson shows as **Revises a saved lesson**, with the current lesson and the proposal side by side. If you approve, it is replaced with the new content, and the history is kept.

See the lessons and the candidate list in Project tools (⋮) → **Project memory**.

### 15.4 Memory settings

Manage the AI's memory in **My settings** → **Develop** → **Memory**.

<img src="assets/en/settings-memory.png" alt="My settings → Develop → Memory — the Target project selection box, the switch to suggest similar past sessions in new chats, and the collapsed Memory protection rules" />

- Choose a project under **Target project** and you can manage the memory on that machine.
- **Suggest similar past sessions in new chats** — When you start a new conversation, it suggests similar past conversations (an app-wide setting, on by default).
- **Memory protection rules** (collapsed) — Write items that must not be remembered in the **New forbidden item** field and click **Add**.
- Once you choose a project, you can find leftover memories and **Delete** them. If you click **Undo** in the notice right after deleting, **within 10 seconds**, it is cancelled.
- **MongoDB memory sync** is an optional feature for organizations that use a company MongoDB. What it syncs is based on the code repository (git origin), and the address you enter is saved only on this computer (**Forget saved address**).

### 15.5 Skill locks

[Signed in] Lock important skill files so the AI cannot edit or delete them. In **My settings** → **General** → **Skills**, turn on the switch next to the name of the skill you want to lock in the **Skill locks** list. The **Skills** menu does not appear in Personal use. You can also see the list of skills registered in the current organization in the **Skills** menu of **Integrations/Extensions** ([16.1](#161-the-integrationsextensions-screen)).

In Claude conversations, the AI cannot edit or delete a locked skill with file-edit tools or terminal commands, even in auto-approve mode. Reading and running it are not blocked, and the lock does not apply to Codex conversations.

---
## 16. Integrations/Extensions and messenger channels

**Connect AI accounts and services like Notion and Slack, install the features you need as extensions, and hand work to Saycode from a messenger.**

### 16.1 The Integrations/Extensions screen

Click **Integrations/Extensions** on the icon rail (old name "Integrations"; a plug icon). The screen is made of a two-level sidebar on the left and the main area on the right. The vertical menu at the top of the sidebar is **Integrations · Extensions · Skills · Plugins**, and the magnifying glass to the right of the title searches the list you are looking at (**Search integrations** · **Search extensions** · **Search skills** · **Search plugins**). Below that, click a name in the **Installed extensions** and **Connected services** lists and its details open on the right.

<img src="assets/en/integrations.png" alt="Integrations screen (Personal use, v0.1.91 screen) — a sign-in note, the empty Installed extensions section, and the Available extensions list. It is now called Integrations/Extensions, a two-column screen with the Integrations, Extensions, Skills and Plugins menus on the left" />

| Menu | What you see |
|---|---|
| **Integrations** | [Signed in] **AI accounts**: the Claude and ChatGPT cards. Click **Connect** to open the AI connection window ([2.2](#22-connect-an-ai-account)); a connected card's manage (⋮) menu has **Check again**, **Add account** and **Disconnect**. Below that is the service list (**Notion · Slack · Google Drive · Gmail · KNOI · Figma · DirectCloud** and more), where connected items come first with a pale green **Connected** badge. In Personal use this menu is disabled and a note says "Sign in to also connect online accounts like Notion and Slack." |
| **Extensions** | Open installed and enabled extensions with **Open**. For installing, see [16.2](#162-install-extensions). At the very bottom are the cards of the browsers the AI uses (**Browser control**, **Ego Lite**, **Aside** and more). |
| **Skills** | [Signed in] The skills registered in the current organization appear with **Shared** or your personal on/off setting. **Manage skills on the web** opens the web screen. |
| **Plugins** | The list of plugins installed in Claude Code on this computer. It appears only when this computer is connected. |

Connector shortcuts in a conversation and the connection settings for a failed schedule also open this screen.

[Signed in] **Connect a service**: Click **Connect** on a service row, and sign in and allow in the browser that opens (for KNOI, enter an API key). Google services connect only with a company account. After you connect, the service row shows a description and the account you connected. To disconnect, choose **Disconnect** in the row's manage (⋮) menu. If the browser cannot open, try again with the same **Connect** button. If you opened it from a conversation, **Return to conversation** lets you pick up what you were writing.

[Signed in] **Several Gmail accounts** — Open **Gmail**, then ⋮ → **Manage accounts** to open the **Manage Gmail accounts** window. Add an account with **Add account**, and **Reconnect** or disconnect each account. You can choose the mailbox to use in a conversation, and automations made earlier keep using the mailbox they were originally connected to (marked **Existing automations**). If you disconnect an account, the automations that used it can no longer read mail. This appears only when the server supports it.

[Signed in] **Expired connector permission** — If a conversation shows a notice that the connector permission has expired, click **Reconnect** on the right. The conversation restarts with the new permission and stays as it is.

[Organization] **Custom connectors** — Connect an MCP server that supports OAuth by its address. In Desktop it appears only for some organizations; other organizations add it on the integrations screen of the web (saycode.ai). Click **+**, enter a **Name** and **MCP address**, add it and click **Connect** on that row. For an MCP registered by an organization admin, click **Log in** on the row.

[Signed in] **Figma design editing** — On the Figma row, click **Connect**, then for each machine and AI (**Claude Code** or **Codex**) click **Connect** and **Allow** in the browser. You do not need to install Claude Code separately. When the status changes to **Ready**, ask the AI for Figma work in a new conversation. If something goes wrong, expand the log with **Show terminal**.

### 16.2 Install extensions

Extensions are add-on features that you pick and install only as needed. Manage them in **My settings** → **Develop** → **Extensions** or under **Extensions** on the **Integrations/Extensions** screen.

1. In the **Available extensions** list, check the purpose and click the install button on the right of the extension you want (for example **Install Telegram channel adapter**).
2. Click **Enable**. (Installing alone does not make it work.)
3. If the requested permissions (for example `channels.receive`, `sessions.control`) show, check them one by one and click **Approve permissions and enable**.
4. Update and uninstall from the manage (⋮) menu on an installed extension's card. To uninstall, click once more in the confirmation. The card first shows the name, purpose and status (**Disabled · Enabled · Active · Quarantined**), and you see the ID, version and permissions by expanding **Details · ID, version and permissions**. Extensions that use an older API are marked **Update needed**.

Official extensions in the list: the **Project templates extension**, the **Plugin manager extension**, the **Public link extension**, the **Telegram, Slack and Discord channel adapters** (use Saycode from a messenger), the **Computer control extension**, the **Moai task board extension** (workspace panel ⋮ → **Moai**), **buzzni.media-preview** and **buzzni.react-source-locator** (attaches the component and source location to an element picked in the browser, [Chapter 9](#9-see-it-fix-it)).

**Ego Lite** (the browser the AI uses) — Click **Connect** on the **Ego Lite** card under **Integrations/Extensions** → **Extensions**.

1. On macOS, Saycode downloads, installs and opens Ego Lite for you. On Windows x64, it opens the matching installer. If it is already installed, it opens right away.
2. When you finish the initial setup in the Ego Lite window, the card shows **Connected**. If you closed the window, click **Set up** on the card.
3. Now attach `#ego-browser` in the Chat or Project composer to hand over web tasks ([6.4](#64-composer-menus-and-special-input)).
4. The card's **⋮ → Disconnect** ends only the Saycode connection and keeps the installed app. It also turns off the `ego-browser` skill for Claude Code and Codex, so new conversations do not use it, and when you click **Connect**, the skill you turned off is restored automatically.

**Aside** (another browser the AI uses) — Click **Connect** on the **Integrations/Extensions → Extensions → Aside** card.

1. Saycode downloads, checks and installs the official Aside browser and the Aside CLI. On macOS, Saycode installs and opens it for you; on Windows x64, install with the installer that opens and then click **Set up** on the card. The card does not appear on other operating systems.
2. As the notice "After installing, sign in in the Aside window." says, sign in in the Aside window and the card shows **Connected**.
3. After that, Aside is connected to the conversations you open on this computer, and the AI reads and operates the tabs of the Aside browser directly. Type `#` in a new conversation's composer and choose `#aside-browser`. For sites that need a login, it uses Aside's password vault.

[Organization] Some organizations see extensions such as **Sayform** (short-form video production; needs Homebrew on macOS) with a buzzni badge. The old **Sayma** (character creation) extension is no longer supported, so you cannot install it any more, and one that was already installed shows **Retired** (your saved work data stays).

You can also install the **Public link** from the window that opens the first time you click **Public link** on a result file card, with **Install**. [Signed in] A signed-in account gets it installed and enabled automatically, once.

Install a downloaded extension file with **Local installation and development** at the bottom of the list → **Install local file**.

### 16.3 Messenger channels

[Signed in] Connect Slack, Telegram and Discord to hand work to Saycode from a messenger and receive progress. It is visible **only in signed-in accounts**, and My settings in Personal use does not have this menu.

1. Open **My settings** → **General** → **Messenger channels**.
2. Find the one you want to use among **Connect Slack / Connect Telegram / Connect Discord**. If a notice says the feature is off, click **Install and turn on** first.
3. Follow the card's instructions in order to create the bot and paste in the token to confirm, then allow the Saycode connection in the messenger.
4. On the first connection, **Where should it run?** appears. The default is to move it to *another machine that responds even when Desktop is off*, so that receiving continues even when you turn off the app.
5. For each connection, choose the AI, model and response level, and in the messenger use commands such as `/settings` and `/stop`.

Slack reads follow-up replies in a thread and earlier posts (for an existing Slack app, add the `channels:history`, `groups:history` and `mpim:history` permissions and reinstall it). On Telegram and Discord, files the AI made are attached to the reply (up to 5). For a connection problem, use **Copy diagnostic information** and check what it copies.

> [!NOTE]
> From a messenger you can control only the projects, machines and work you have allowed. This connection is also used for schedule result delivery. Slack can receive them in a channel, not only in a personal conversation ([13.2](#132-advanced-options)).

### 16.4 Control the computer and browser

[Developer] To let the AI operate other apps on this computer or a browser, first give it permission. This is for macOS and is an optional feature still being tested. It can be used only on a personal machine you registered yourself, or on a dedicated machine you registered that is assigned to you.

1. In the profile menu → **Developer feature settings**, turn on **Show computer and browser control settings**.
2. Open **My settings** → **AI** → **Computer & browser control**.
3. On the **Accessibility** and **Screen Recording** rows, click **Open System Settings** to open that privacy screen.
4. If the status is **Needs allowing**, click **Request access**, and allow it in the macOS prompt or turn on CuaDriver in the System Settings list. If CuaDriver is not in the list or the status is `Cannot check`, click **Open System Settings** and drag the CuaDriver icon that appears at the bottom right of the screen into the list.

**Browser connection** — How to connect the Chrome you normally use directly is explained in [16.5](#165-browser-control) below. If you need a browser just for the AI, use **Ego Lite** or **Aside** in [16.2](#162-install-extensions).

> [!NOTE]
> If an update changes CuaDriver, you need to click the install button on that screen and **Check OS permissions** once. While the AI operates your screen, the [Computer use indicator](#143-notifications-and-the-floating-approval-panel) appears and you can stop it right away with **Esc**.

### 16.5 Browser control

[Signed in] Connect the **Chrome** you normally use directly to Saycode so the AI can read and navigate the tabs you have open. It is Desktop only and available only in a signed-in account, and you do not need a personal AI account. You can connect only after registering this computer, and on a shared or company computer you see "Shared and company computers can't connect this way."

1. On the **Browser control** card in **Integrations/Extensions → Extensions**, or in **My settings → AI → Browser control**, click **Start Chrome connection**. If this computer is not registered yet, the registration window opens, and when it is done you pick up where you left off with **Return to Chrome connection**.
2. If you do not have the Chrome extension, click **Open Chrome Web Store**, click **Add to Chrome**, check the permissions and click **Add extension**.
3. Back in Saycode, click **Continue connection** on the card (if the extension is off, **Turn on extension**).
4. Check the Chrome profile shown and allow the connection (**Connect Chrome profile**). If there are several profiles, click the button with the name of the profile where you installed the extension.
5. When it is connected you see "Connected to this computer's Chrome", and it automatically checks that Chrome answers a tab lookup.

From the card's More menu you can use **Test Chrome control** ("Chrome control test passed."), **Check connection again** and **Disconnect** (if that fails, **Retry disconnect**).

- **Continue from a conversation** — If a conversation needs a Chrome connection, a notice and **Start Chrome connection** appear. When the connection is confirmed, check your original request, and after the AI's response ends, click **Continue task** to pick up the work that stopped. If the conversation shows an address it opened, you can open it with **View in Chrome**.
- **Approval and Always allow** — For the approval card that appears when the AI tries to use Chrome, see [14.4](#144-ai-tool-rules). If you turn on the **Always allow** switch in **My settings → AI → Browser control**, the basic actions on the connected Chrome profile (listing tabs, opening a new tab, reading a page, scrolling and navigating) are allowed even in new conversations or after a restart, and clicking and typing are still confirmed separately. If you turn it off, the connection stays and only the saved approvals are cleared.

---
## 17. Machines and mobile

**Register and manage the computers where the AI works, and watch the same workspace from your phone.**

### 17.1 Machines

This computer automatically becomes a machine at first run (Getting started). If you also register other computers, such as GPU servers and build servers, the AI can work right next to your code and data.

<img src="assets/en/settings-workpc.png" alt="My settings → Develop → Machines — the This computer entry (rename pencil, online badge, CPU, Memory and Disk bars, the Details and delete buttons), the Refresh and Register machine buttons, and Paths allowed on this PC below" />

**See the list** — In **My settings** → **Develop** → **Machines**, see the **Machines I registered** list (when you are [Signed in], **Shared machines** are listed separately). Each row shows the name, connection status, operating system, last activity and CPU, memory and disk usage.

- The pencil next to the name renames it, and the trash can at the far right deletes it (click once more in the confirmation window).
- See the machine ID, owner, CLI version and daemon (background program) status in the card that appears when you hover over the name, or in the **Details** window (it shows each item's name and value on one line; close it with × or Esc).
- On Windows, the **Exclude the workspace folder from Windows Search** switch on the **Windows Search indexing** card takes your work folders out of the search index (no administrator rights needed).
- The **Details** window of this computer also has an **Enhanced security mode** switch. You can change it right in the app, so no terminal command is needed. Clicking **Turn off enhanced security** lets the Saycode server receive a copy of this machine's key and read files or run commands on it, so it asks whether to restart the runner. **Turn on enhanced security** works only after you finish all running conversations, and because the machine's key changes, you may need to verify the key again on other devices or save this PC's automations again. If the runner is stopped after the change, click **Restart the runner**.
- [Signed in] The row's ⋮ menu has **PC sharing settings** and **Take work from other PCs** ([17.3](#173-hand-work-to-another-machine)). In Personal use there is no ⋮ menu.

**Paths allowed on this PC** — At the bottom of the same screen, you directly allow paths outside your home folder or a whole drive (C and D drives and so on). Click **Add path** and **Choose folder…** and a list of drives (`/` on macOS) appears; once you pick one, it is allowed. In an allowed path you can start new conversations and add folders to a conversation, and if you cancel the permission in the same list, it is blocked again. A conversation already in progress picks it up only **after it restarts**.

> [!WARNING]
> If you allow a drive, other devices connected with the same account can also reach that drive. Allow only the drives you need.

**Register another computer**

1. Click **My settings** → **Develop** → **Machines** → **Register machine**.
2. Choose the machine type. If you are signed in, it is a **Dedicated machine** or a **Shared machine**; in Personal use, it is **Personal**.
3. Click **Generate code**, install the CLI on the computer you want to register, and run the command shown on screen on that computer.
4. A few seconds later, when it shows **Online**, you are done. You can now choose that machine when creating a project, from profile menu → **Select machine**, or from the machine name at the left of the bottom bar → **Change machine** ([3.5](#35-bottom-bar)).

The **Choose a machine** window is a grid of cards where you can compare the machine name, operating system and whether it is this computer. Move with the arrow keys and press Enter to choose. The computer you are using now carries a green **This computer** badge, and if you have not registered it yet, click **Register this computer** in the bottom bar. The machine of a project or conversation you already started does not change here.

> [!NOTE]
> With a signed-in account, register the computer you are using right now with the **Register my computer** button. On a server your company runs separately, you run the login command on the new PC and approve the connection code it shows on the server. If "This PC's connection program is not running." appears right away during registration and keeps appearing, send the file made with **My settings → About Saycode → Troubleshooting → Save Diagnostics…** to the support contact ([20.3](#203-ask-for-help)).

**PC sharing settings** [Organization] — Change an organization machine into a **Shared machine** that several people use, or into a **Dedicated machine** that only one person uses. After switching to shared, check the **Users with PC access** and **Save**.

**Use your own AI account on a shared Mac** [Organization] — On a macOS machine (13 or later, installed in the Applications folder) that you switched to a shared PC, if the owner wants to connect a ChatGPT or Claude account, first separate the team work so it runs in a different macOS account with **Set up personal AI protection**. It needs macOS administrator approval (approve the Saycode helper under Login Items in System Settings), and while it runs you see **Setting up protection…**. Before the protection is set, it checks the existing projects and organization AI, and if there is a problem it does not change the PC type. Before connecting, a "Connect your AI account on this shared PC?" window appears. The connected AI account is used only in **personal conversations you start yourself on this Mac**, and its usage counts toward your personal account. After connecting, choose it from the AI account menu in the Chat composer.

**Update the machine's CLI** — If there are machines to update, an **UPDATE** button appears to the right of **Shared PC** in profile menu → **Machine**. Click it and the machine list appears in the **Aplus CLI update** window; click **Update**. **Hide for a day** hides the button for a day. In an organization account, an **Update CLI** button may also appear in the bottom bar.

### 17.2 Mobile link

<img src="assets/en/mobile-companion-crop.png" alt="My settings → General → Mobile link — the Mobile connection QR (blurred), the Reachable only on the same network (LAN) badge, the Connection link with the Copy link button, and the collapsed Advanced section" />

> [!NOTE]
> **Requirements**: It is visible when you are signed in with an account on Saycode's official server or are in **Personal use** on this computer. It is not visible on a server your company runs separately.

1. Install the Saycode mobile app on your phone. To connect without an account, tap **Connect with Desktop QR** on the app's sign-in screen.
2. On the desktop, open **My settings** → **General** → **Mobile link**.
3. Scan the **Mobile connection QR** with the phone app. If you signed in with an account and the QR has expired, click **Create new QR** and scan again.
4. On the same network, the QR alone connects right away (the **Reachable only on the same network (LAN)** badge). You can also send the connection link with **Copy link**.
5. To connect from a different network, expand the collapsed **Advanced: connect from other networks** and click **Turn on server sharing** → **Turn on app connection sharing**.

Once connected, you can watch the conversations of the same workspace in real time, and get the **Mobile completion push** (**My settings** → **Notifications**, on by default) the moment a long task finishes.

### 17.3 Hand work to another machine

When you have two or more machines, the AI in a conversation on one PC can create a new conversation on another connected PC, hand it work and check the result. In Personal use with only one machine, this setting does not appear.

1. In **My settings** → **Develop** → **Machines**, on the row of the PC that will receive the work, click ⋮ → **Take work from other PCs**.
2. Turn on the switch for the PC that will send the work. Both PCs must be on and running the latest Saycode.
3. In a conversation on the sending PC, ask for it, for example "Run the full test suite on the shared build PC."

- The handed-over conversation runs under the **receiving PC's policy** (sandbox and AI account), and permission requests are answered in that conversation on the receiving PC.
- It shows in the sending conversation's **child conversation** list together with the machine name.

---
## 18. Teams and organizations

**Signing in opens the features you use with your team.** This chapter lists at a glance the features that need sign-in (or an organization). With just a local workspace you can use Chat, projects, worktrees, Work completion and the workspace entirely.

### 18.1 Features that need sign-in

| Feature | Where | Description |
|---|---|---|
| Organization start and switching | After sign-in, **Select an organization**, the organization name at the top of the list sidebar, profile menu → **Select organization** | Choose the organization to work in and register this computer as an organization machine. If you belong to several organizations, click the organization name at the top of the list sidebar to switch. An organization you cannot enter right now because of an IP access restriction shows **Restricted**. In Personal use only **Personal workspace** is shown. |
| Create or join an organization | **Create a workspace**, **Join with an invite code**, **My settings → General → Join another organization** | Accept or decline invitations you received, or join with an emailed invitation link. |
| **Organization admin** | Top of the profile menu, the shield icon next to the organization name in the list sidebar | A web admin console for owners and admins only — members, teams, permissions, model policy, audit log, **invite users**, security setup (two-step verification, recovery codes), and under operations **LLM usage and cost** → **usage statement** (CSV/print). |
| **Device control** [Organization] | Sign-in | When an admin turns it on, members sign in only from the desktop app on a registered company PC. The first PC you sign in on is registered automatically, and on any other PC the **This PC is not registered** window opens. If you like, write a **Reason (optional)**, click **Request device change**, and on the "Waiting for admin approval" screen click **Check approval**. When it is approved, click **Sign in again** on the "Device change approved" screen, and your previous PC is signed out. If it is declined, you see "Device change declined" and the admin's note. An app of an older version cannot sign in to an organization with device control, so update it. The organization admin window opens only on a registered PC too. |
| **IP access restriction** [Organization] | Sign-in | Your organization can be used only from the IPs an admin allowed (the company network or VPN). If you sign in from a network that is not allowed, a notice says "You can sign in only from a network your organization allows…". If you go outside the allowed range while using it, the **Access to this organization is restricted** screen shows the current organization, your current IP and the access status (what you were writing is kept, and when it is allowed you return to the original screen), and you choose **Check again**, **Switch organization** if there is another organization you can enter, or log out if there is none. A PC that has signed in to this organization account before is treated as a company-managed PC, so **Personal use** on the sign-in screen and **Switch to local-only mode** in the profile menu are hidden. |
| Project sharing and working together | Project settings → **Project sharing**, **Work together** | Set visibility and sharing teams, and invite teammates (project owner). The sidebar list filters by **All / My projects / Collaborating / Shared with me**. |
| Shared machines and integrations | **PC sharing settings**, connectors, messenger channels, public links, schedules, **Contact support** | See [13](#13-schedules) and [16](#16-integrationsextensions-and-messenger-channels). |
| Organization AI accounts | **My settings → General → AI Tools → Connect organization accounts**, the **AI usage** window | Automatically chooses and replaces the organization Claude account. When a limit is reached, it moves to another assigned organization account and runs right away, and waits only when all of them are at their limit. You can also continue with a personal Claude (**Allow personal Claude accounts on this computer**) ([7.4](#74-the-ai-usage-window)). The card for connecting Claude Code and Codex in your terminal to Saycode is in **AI Tools** too ([7.7](#77-connecting-claude-code-and-codex-in-the-terminal)). |
| **saycode plan · Internal AI** | The model button in the composer | One model menu shows the **saycode plan / AI account / Internal AI** sections together, and choosing a model also decides its connection. The saycode plan appears only when your organization provides it, and **Internal AI** only when one is assigned → [7.6](#76-saycode-plan-and-internal-ai) |
| **Deploy** | Project header | Deploy a cloud project you own that meets the deployment conditions to test or live service → [Chapter 11](#118-deploying) |
| **Dashboard** · **My Documents** [Organization] | The icon rail on the left | Visible only to some organizations. The Dashboard is a screen that gathers what you need to answer or check, your activity and team news, and My Documents is a screen that gathers your documents → [3.6](#36-dashboard-and-my-documents) |
| **Organization policy** | **My settings → General → Security** | See the limits an admin set. Only allowed models can be chosen, and even when you choose model **Auto**, it is decided from the models the policy allows. |
| End-to-end encryption and security | **Two-step security**, **Recovery key** and **Browser approval** (trusted devices) in the **Security** group, **AI Tools → Verify encryption key** | Encrypts conversations so they can be opened only on trusted devices. Keep your recovery key safe → [14.8](#148-two-step-security-recovery-key-and-browser-approval) |
| **Login vault** | **My settings → General → Security → Login vault** | Keeps site logins encrypted on this PC, and the AI types them for you after you allow it → [14.7](#147-login-vault) |
| Other | **Continue with Google** (login screen, only when the server supports it), **Add to My Documents** (more menu on a result file card), **Report** (error popup) | [Chapter 1](#1-install-and-first-run), [4.3](#43-view-save-and-share-result-files), [20.3](#203-ask-for-help) |

> [!TIP]
> If you want to keep using Personal use projects on this computer even after signing in, turn on profile menu → **Developer feature settings** → **Use standalone mode alongside your account**. **Switch to local-only mode** appears in the profile menu, and to return, click **Back to account**.

> [!NOTE]
> End users who open deployed app and report URLs do not need a seat. Local projects stay as they are even after you sign in.

---
## 19. Keyboard shortcuts

**The keys below are for macOS. On Windows, use Ctrl instead of ⌘ and Alt instead of ⌥** (⌃ and ⇧ are Ctrl and Shift). You can search and change all shortcuts in **My settings** → **General** → **Shortcuts** (on macOS it also opens from the menu bar under **Help → Keyboard Shortcuts**). Click an action name to expand its description, click the key button on the right and press the new combination to change it (Esc cancels, and a changed item can be restored with **Default**).

<img src="assets/en/settings-shortcuts.png" alt="My settings → General → Shortcuts — the Messages sent during a response choices, the Find an action or key search box, and the shortcut list under Find" />

| Group | Action | Shortcut |
|---|---|---|
| Find | Open the search window (the shortcuts screen shows them as **Project search** / **Conversation search**) | ⌘K / ⌘⇧F |
| | **Quick Open** / find and run a command (named Find and run an action) | ⌘P / ⌘⇧P |
| | Search this conversation | ⌘F |
| Conversations | New conversation (tab) / close tab / reopen closed tab | ⌘T / ⌘W / ⌘⇧T |
| | Next and previous conversation tab | ⌃Tab / ⌃⇧Tab |
| | Conversation tab to the left and right | ⌘⇧[ / ⌘⇧] (Ctrl+PageUp / Ctrl+PageDown on Windows) |
| | Previous and next conversation in the list | ⌃⇧[ / ⌃⇧] |
| | Go to the first through ninth pinned conversation | ⌘1 ~ ⌘9 |
| | Go to a conversation that needs attention | ⌘⇧J |
| Composer and AI | Add files or photos | ⌘U |
| | Stop the response (outside terminals) | ⌘. |
| | Next model / next effort | ⌘⇧M / ⌘⇧L |
| | Send the other way during a response (with the default setting, **Steer now**) | ⌘Enter |
| | Recall a previous request in an empty composer / search prompts | ↑ / Ctrl+R (macOS) |
| | Allow and deny permission requests / AI question choices | Enter·Esc / 1 ~ 9 |
| | Undo archive, pin and snooze | ⌘Z |
| Files and work panels | Collapse and expand the work panel / show and hide the **file tree** | ⌘⇧B / ⌘⇧E |
| | Open a terminal in the work panel / show and hide the **bottom terminal** | ⌃\` / ⌘J |
| | Open the **Diff** tool / open the **Browser** | ⌃⇧G / ⌃⇧O |
| | Save file (in the file editor) | ⌘S |
| | **Add to chat**: the selected code or terminal output | ⌘L |
| Split the view | Split conversation / terminal / browser to the right | ⌘⌥C / ⌘⌥T / ⌘⌥B |
| | Split conversation / terminal / browser downward | ⌘⌥⇧C / ⌘⌥⇧T / ⌘⌥⇧B |
| App | Open the **Work board** / new window | ⌘⇧A / ⌘N |
| | Collapse and expand the sidebar / open My settings | ⌘B / ⌘, |

> [!NOTE]
> Opening and splitting the **Browser** appear in the list only in organizations that can use the Browser panel ([8.5](#85-browser-and-preview)). Splitting a **conversation** is used with **Multi-chat mode** in the profile menu ([10.9](#109-multi-chat-mode-and-split-view)). ⌘K and ⌘⇧F open the same search window. Choose the scope with the **All · Chat · Projects · Artifacts** filters at the top, and before you type a query it shows recent chats, project conversations and artifacts ([10.8](#108-find--conversation-search-and-quick-open)). ⌘L works when you select code or terminal output (work panel or bottom terminal). ⌘W, ⌘Z and ⌘Enter are **Basic shortcuts**, so you cannot change them; Enter/Esc for permission requests can be turned off with the **Answer permission requests with Enter and Esc** switch above the search box.

**Send settings** — At the top of this screen, **Send message with** (**Enter sends** / **⌘Enter sends**) and **Messages sent during a response** (**Add to queue** / **Steer now** / **Stop and send**) set the send keys. If you choose **⌘Enter sends**, Enter adds a new line, and the key for sending the other way during a response becomes ⌘⇧Enter. For how each option works, see [6.6](#66-the-queue--stack-your-next-requests-while-the-ai-answers).

<img src="assets/en/settings-shortcuts-send-mode.png" alt="My settings → Shortcuts, top of the screen — Send message with (Enter sends, ⌘Enter sends) and Messages sent during a response (Add to queue, Steer now, Stop and send)" />

---
## 20. Troubleshooting and FAQ

### 20.1 How to read conversation status

| Indicator | Meaning |
|---|---|
| Spinning icon / *Responding* | The AI is working right now. Even after the response ends, the icon stays if background work is running. |
| *Idle* | Waiting for the next instruction. |
| Orange **Awaiting** badge after the title / *Awaiting input* | Waiting for an answer to a question or permission request. **The AI has not stopped; it is waiting for you.** The badge disappears once you send or skip the answer. |
| Red diamond / *Failed, not yet opened* | A conversation whose response ended in failure. The dot goes away only after you open and read the conversation yourself, and you can bring it back with **Mark as unread** in the conversation menu. |
| *Background work running* | The response has ended, but something the AI started, such as a shell or a monitor, is still running. In **N background tasks running** above the composer, you can **Stop** them one by one. |
| *Done* · archived | A conversation wrapped up with Archive & Done. Bring it back with **Unarchive**. |

### 20.2 Update the app

- When a new version is out, an **Update Available** card appears. If you keep the bottom bar ([3.5](#35-bottom-bar)) on, an **Update** button also appears next to the app version on the right, and you use it to reopen the card after you closed it or after an update failed. Click **Update**, and while it downloads, the ring beside the notification bell fills with the progress; when the download finishes, the card opens again and **restarts automatically after 10 seconds**. You can choose **Restart now** or **Later** (applied when you quit the app), and you can choose **Restart now** even while waiting for a response. You can also check yourself with profile menu → **Check for updates** (installed official build) or **My settings** → **About Saycode** → **Check for updates**. **About Saycode** is pinned at the bottom of the left menu in both General and Develop, and the app version appears on its right.
- If the update server does not respond, the card tells you to try again in a moment or to check your connection.
- If several versions have piled up, it installs the latest in one go. After the update you go straight back to your work screen; see what changed, in the app's language, under **Release notes** on the card before installing, or after installing in **My settings** → **About Saycode** → **Release Notes** (on macOS, the menu bar's **Help → Release Notes**).
- If the app still opens on the old version after the restart, it downloads again right away, and the profile menu shows "Last update did not take effect — downloading again" with the progress. If the **Restarting the app** window does not close after 45 seconds, click **Check again**.
- On Windows, only the changed parts are downloaded and the new version is prepared in advance (the card shows **Preparing Update**). If **Update Failed** keeps appearing, install it yourself with the full installer (.exe) from the official download page. When you update with the full installer, an **Installing the update** window appears, and if the new version does not open, a button to open the current version appears. If a program running inside the install folder blocks the update, use the (i) button under the error notice to see and copy the blocking process (PID, name and path), and **Clean up processes and update** cleans them up and then updates right away without downloading again.
- The notice to update the Saycode CLI on a machine opens from the **UPDATE** button in profile menu → **Machine** ([17.1](#171-machines)).
- When you quit the app, it tells you if a conversation is responding or a scheduled task is running. The choices are **Cancel / Stop Chats and Quit / Keep Running** ([14.3](#143-notifications-and-the-floating-approval-panel)).

### 20.3 Ask for help

- **Save Diagnostics** — **My settings** → **About Saycode** → **Troubleshooting** → **Save Diagnostics…** (on macOS it is also in the menu bar under **Help → Troubleshooting**). It saves a zip with tokens, keys and emails masked, and the file stays on this computer, so check it once before sending it to support. **Copy Version Info** also copies the app and OS versions.
- **Report an error** [Signed in][Organization] — Expand **More** in an error popup to see the diagnostic information (cause, wait limit, time it occurred, app version). Click **Copy**, or if you are signed in with an organization account, click **Report** to send it straight to the Saycode team (conversation content is not sent). In Personal use there is no **Report** button, only **Copy**.
- Read the release notes in **My settings** → **About Saycode** → **Release Notes** (on macOS, **Help → Release Notes**).
- Profile menu → **Ask on KakaoTalk** (Personal use), [Signed in] **Contact support**.
- Contact: [saycode.ai](https://saycode.ai) · technical inquiries [ryan@buzzni.com](mailto:ryan@buzzni.com)

### 20.4 Frequently asked questions

**Q. When I try to start a conversation, the composer is disabled and only a notice appears.**
A. It means there is no online machine or no connected AI. Click **Open machine settings** / **Connect my AI account** in the notice, or reopen [Getting started](#2-getting-started). The text and attachments you were writing are kept as they are.

**Q. I cannot connect an AI / I do not have a paid AI account.**
A. Connect Claude or ChatGPT with **Connect** in **My settings** → **General** → **AI Tools**, or use **Start with free models** (Opencode) ([7.5](#75-start-with-free-models-opencode)). An account that is only signed in on this computer is used only after you click **Connect** once in Saycode ([2.2](#22-connect-an-ai-account)). For how much the free models allow, see [20.5](#205-how-much-can-i-use-free-models).

**Q. Menus like Work board, CPU & memory and the bottom bar do not show.**
A. You need to turn on the matching switch in profile menu → **Developer feature settings** ([3.4](#34-developer-feature-settings)). The bottom bar at the very bottom of the screen is on by default, but it disappears if you turn off **Show bottom bar** on the same screen.

**Q. I cannot create schedules, use messenger channels or connectors, or create public links.**
A. These need sign-in. The menu or button may be visible, but they cannot be used in Personal use, so sign in with profile menu → **Login** ([Chapter 18](#18-teams-and-organizations)).

**Q. The Preview or Browser tab is missing or empty.**
A. In Personal use the Preview and Browser tabs are not shown; they appear only on some organization accounts ([8.5](#85-browser-and-preview)). In Personal use, save the dev server command and port under project settings → **Develop** → **Run**, ask the AI *"keep the dev server running and tell me the address to open"*, and then open `http://localhost:<port>` in the web browser you normally use.

**Q. I archived a conversation by mistake.**
A. Press ⌘Z within the 10 seconds the archive notice is showing. If time has passed, use **Unarchive** in **My settings** → **General** → **Conversation archive** (for Chat, the **Chat archive** tab).

**Q. A response was cut off midway.**
A. If you did not stop it yourself, the reason shows in the notice line, so click **Continue**. A response that failed with an error shows **Try again**. A response you stopped yourself leaves only the notice "The run was stopped." with no button, so just send the same request in the composer again. If it says "The AI response stopped because it was longer than one reply allows", ask for large files to be written in several parts. If an AI provider outage notice is shown above the account area of the sidebar, check the **Status page**. If you hit a usage limit, retry at the reset time or continue with another account or AI ([7.4](#74-the-ai-usage-window)).

**Q. A Claude conversation went over 80% of the context.**
A. Click the circular context icon to the left of the model button inside the composer to see the breakdown, then use **Compact conversation** or move to a new conversation ([6.3](#63-what-to-know-about-the-composer-first)).

**Q. The Getting started row keeps showing in the sidebar.**
A. It disappears on its own once you finish all the steps. Even before that, hover over the row and click **Hide from sidebar** to hide it ([2.3](#23-reopen-it-later)).

**Q. The terminal closed.**
A. When the shell exits, **Exited** and **Reopen** appear over the terminal. Reopen it with **Reopen** or Enter. For a terminal that is not kept, the time left before it closes and the reason are shown ([8.7](#87-bottom-terminal)).

**Q. Computer control stops at the CuaDriver install notice.**
A. After an update you need to install CuaDriver and run **Check OS permissions** once. Computer control cannot be used on shared PCs or on other people's machines ([16.4](#164-control-the-computer-and-browser)).

**Q. I signed in but see "This PC is not registered" or "Access to this organization is restricted".**
A. Your organization admin has turned on device control or an IP access restriction. If the PC is not registered, send a **Request device change** and wait for the admin's approval, and if the network is not allowed, connect to the company network or VPN and click **Check again** ([18.1](#181-features-that-need-sign-in)).

**Q. The AI has to sign in to a site. Can I tell it my password?**
A. Do not write the password in the conversation; save it in **My settings → General → Security → Login vault**. When the AI meets a login screen, a permission card appears, and the AI gets only the result that the login is done, without ever receiving the password ([14.7](#147-login-vault)).

**Q. I deleted a worktree / the AI stopped after repeating the same thing.**
A. Restore a deleted worktree from **Snapshot archive → Restore** in the worktree window ([11.6](#116-worktree-safety-net)). If it stopped because of loop detection (**Stop the session automatically on loop detection** under **Development automation**), split your request into smaller ones or get another AI's view with **Request independent review…**.

### 20.5 How much can I use free models?

**What is officially confirmed**: The OpenCode Zen documentation (checked November 1, 2026) describes most free models as "free for a limited time" and **does not publish limits such as a daily token count or number of requests.**

**Rough figures (unofficial)**: Users have reported the following in GitHub issues such as [anomalyco/opencode#15585](https://github.com/anomalyco/opencode/issues/15585).

- The limit looks **daily** and **resets at local midnight**.
- Many estimate daily usage at **about $0.30 worth (roughly 300K–500K tokens)**.
- If you send many requests in a short time, people report a brief throttle at **around 15–20 requests per minute**.

> [!NOTE]
> These numbers are **only user observations and estimates.** OpenCode has not published or confirmed official limits, and they **can change at any time** by model and over time. Do not base your plans on them.

**When you go over**: The response may show a notice such as `Free usage exceeded`. When a free model hits its limit, Saycode switches automatically to another free model **up to 3 times** and never moves on to a paid model. If you are still blocked, pick one of these.

1. **Wait for the reset.** Try again after the next local midnight.
2. **Switch to another free model.** In the model button of the composer, pick a different `Free` model under Opencode ([7.5](#75-start-with-free-models-opencode)).
3. **Connect a paid AI.** In **My settings** → **General** → **AI Tools** → **Connect**, connect Claude or ChatGPT to carry on without worrying about the limit ([2.2](#22-connect-an-ai-account)).

> [!WARNING]
> For company or customer code and confidential material, use only free models whose provider states that they **do not retain input and do not train on it**, or connect a paid or organization AI. Check each model's policy in the [OpenCode Zen docs](https://opencode.ai/docs/zen/).

---
## Appendix A. Renamed terms

A correspondence table for readers who know the UI from around v0.1.50 or from before v0.1.81. Many English names did not change, so only the names that did are listed here. (For example, **Machine**, **Agent**, **Worktree**, **Commit**, **Commit & PR** and **Quick Open** keep their English names; wording changes that apply only to the Korean UI are not listed.) The names that changed in v0.1.82–v0.1.91 are collected in the lower part of the table, those that changed in v0.1.92–v0.1.109 below that, and those that changed in v0.1.110–v0.1.120 at the very bottom.

| Old name | New name | Where and notes |
|---|---|---|
| Settings | **My settings** (**General** / **Develop**) | Profile menu → My settings, **⌘,**. **Preferences** stays as the name of a group inside General |
| Review panel | **Diff** | Add tool panel |
| Onboarding checklist | **Getting started** | My settings → General → Getting started |
| Default (model) · AI picker + model + reasoning effort | **Auto** (model step) · **one button with a two-level menu** (AI → **Model** / **Effort**) | The model button at the lower right of the composer. Since v0.1.120 there is no **AI Auto** choice that also leaves the AI to the app (see the table at the bottom) |
| The AI usage chip in the conversation header (`✱ 71%/17%…`) | The **AI remaining usage** bar and number in the lower row of the composer (also shown in the bottom bar) → the **AI usage** window | The two values for 5 hours and 7 days became one value per AI (`53%`), and the window has only a **7 days** column (the saycode plan has a single **This month** limit). **Show all-PC usage** is a separate developer switch |
| The `Context N%` text button · a circular gauge and `N%` | A circular context icon (no number) | Inside the composer, to the left of the model button; click it for the percentage and breakdown ([6.3](#63-what-to-know-about-the-composer-first)) |
| Saycode Home · the Chat/Build/Develop tabs on Home | The start screen tabs **Chat · Project · Develop** | Build is a toggle in the **Project** tab's composer ([5.1](#51-the-project-and-develop-tabs-on-the-start-screen)) |
| New project / Open existing folder / Clone from Git URL / Import from ZIP | The **New project** window's tabs **New project / Git repository / ZIP or files** | An existing folder is chosen with **Work folders → Add** on the **New project** tab. The Develop cards are **Create a project / Import code repository / Import ZIP/files** (the old **Use a machine folder** card is gone, and if the machine has svn, an **SVN import** tab is added) |
| Agent Board | **Work board** (hidden by default) | Developer feature settings → Show Work board menu |
| Check with the current agent / Self review | **Self review** | Rounds are under **Advanced settings…** |
| Hand off to an independent reviewer | **Request independent review…** | **Review history** tab |
| Mark done | **Archive & Done** | |
| Pin (Quick Commands) | **My prompts** (inside the composer's **⋯** menu, **Save current message**) | It used to be a bookmark icon under the composer |
| File checkpoint protection | **File checkpoints** | ⋯ menu of a new conversation |
| Outputs | **Artifacts** | The **Artifacts** view |
| **Send now** (queued row button) · send a queued request now | **Steer now** | Passes the request to the AI right away without stopping the response. Default shortcut ⌘Enter ([6.6](#66-the-queue--stack-your-next-requests-while-the-ai-answers)) |
| **Restore** (Conversation archive) | **Unarchive** | Also used on Work board cards and in the personal chat menu. **Restore** for file checkpoints and worktree snapshots is unchanged |
| **Log out** (while in Personal use) · **About** (My settings) | **End personal use** · **About Saycode** | **Log out** of a signed-in account is unchanged. **About Saycode** is pinned at the bottom of settings |
| **N child agents** | **N child conversations** | The link back is **Go to parent conversation**. The setting name **Child Agent calls** and the term **Agent** are unchanged |
| **Deny with a reason** · **Deny with this reason** | **No, do this instead** · **Deny and send** | Permission card ([14.2](#142-handle-approval-cards)) |
| The **Conversation summary** button (top of the rail) | ⋮ → **Show conversation summary** | When [Developer] **Show conversation summary menu item** is on |
| ⌘⇧E (next effort) | **⌘⇧L** | ⇧⌘E now shows and hides the **file tree** ([Chapter 19](#19-keyboard-shortcuts)) |
| Quick search (shortcuts screen) | **Quick Open** | The shortcuts screen now also uses **Quick Open** |
| AI Models | **AI Tools** | My settings → General |
| Integrations | **Integrations/Extensions** | Icon rail menu ([Chapter 16](#16-integrationsextensions-and-messenger-channels)) |
| Continue with another agent | **Continue with an AI tool** | You can also choose another model of the same AI. Each message has **Continue from here** ([10.7](#107-continue-and-branch)) |
| New session on subscription | **Continue on AI account** | Conversation header when you hit the saycode plan limit ([7.6](#76-saycode-plan-and-internal-ai)) |
| Start in existing directory (Chat +) | **Choose work folder** | [4.2](#42-create-documents-and-work-folders) |
| The Saycode instructions and Notifications steps of Getting started | Saycode default instructions in **System Prompt** · Send test notification in **Notifications** | Getting started has two steps: Saycode CLI → AI tools |
| Additional directories | **Additional folders** | Files tab, project ⋮ → **Add folder** |
| Uncommitted / Whole branch (Diff tab) | **Uncommitted / All / By turn** | [8.3](#83-the-diff-tab) |
| Undo (archive notice button) | ⌘Z | The notice keeps **Go to archive** ([10.4](#104-archive--tidy-up-what-you-do-not-need-now)) |
| Auto Router | **Automatic model selection (Auto Router)** | ⋯ menu of a new conversation |
| Chrome connection (Saycode Browser Extension) | **Browser control** (Chrome connection). The browsers just for the AI are **Ego Lite** and **Aside** + `#ego-browser` and `#aside-browser` | [16.5](#165-browser-control), [16.2](#162-install-extensions) |
| Which organization will you work in? | **Select an organization** | After signing in with an organization account |
| Bots · Show bots (experimental) | **Saybot** · **Show Saybot (experimental)** | **Saybot** on the icon rail ([12.4](#124-saybot-experimental)) |
| The **Developer mode** switch in the profile menu | **Multi-chat mode** | Open conversations in several tabs and view them split ([10.9](#109-multi-chat-mode-and-split-view)). **Developer feature settings** in My settings is unchanged |
| The **Connection** tab of the model menu · **AI Auto** | (gone) one model menu | When you choose a model in the saycode plan, AI account and Internal AI sections, the connection is decided too. You can change it in the same conversation ([7.6](#76-saycode-plan-and-internal-ai)) |
| The usage details expander in the saycode plan window | (gone) | The usage share and tokens by model show right in the usage window |
| The AI button, AI usage chip, CPU & memory and machine name at the left of the lower row of the composer | The model button at the lower right, the **AI remaining usage** bar next to **⋯** | CPU & memory, the machine name and updates moved to the **bottom bar** at the very bottom of the screen ([3.5](#35-bottom-bar)) |
| The orange question icon on a sidebar conversation row | The orange **Awaiting** badge after the title | |
| The **Try again** button on a response you stopped yourself | (gone) | Send the same request in the composer again |
| Getting started **Required 4/4** | **Required 2/2** | Only Node.js and Git are required; Claude Code and Codex are optional tools ([2.1](#21-the-steps)) |
| Trusted devices inside Security | **Trusted devices** in **Browser approval** | You need to verify your saved key in **Recovery key** before you revoke ([14.8](#148-two-step-security-recovery-key-and-browser-approval)) |
| **Security** inside the Account group | A separate **Security** group | **Two-step security · Browser approval · Login vault · Recovery key** are together here ([B.1](#b1-general-area-menus)) |
| The file list with a text **Refresh file list** button in the **Convert to project** window | A small refresh icon (tooltip **Refresh file list**) · the **Convert** button | A conversation with no files to move does not show the file box ([4.5](#45-move-a-chat-conversation-into-a-project)) |
| **Show AI Browser notice** in Developer feature settings | **Show AI Browser shortcuts** | **Say Browser** is added to the icon rail ([9.5](#95-say-browser)) |
| The Sayma extension | (support ended) | It disappears from Integrations/Extensions, and one that was installed shows **Retired** |

---
## Appendix B. Menu and settings map

Here the names of menus and buttons not covered in the main text are collected in one place. Use it like a dictionary when you have a name to look up.

### B.1~B.2 Menus in My settings

My settings (profile menu → **My settings**, ⌘,) has the **General | Develop** switch at the top, the **Search settings** box and the left menu. Below are the menus you actually see in Personal use, from top to bottom. Menus with a **Desktop** badge open only in the desktop app. Settings search also understands related words; for example, typing `device` opens **Machines**.

#### B.1 General area menus

| Group | Menus (detailed description) |
|---|---|
| Account | **Getting started** ([Chapter 2](#2-getting-started)) · **Profile** (display name; `Guest` if not set) · **Conversation archive** ([Chapter 10](#10-manage-conversations), two **Auto-archive** switches) · **Mobile link** ([Chapter 17](#17-machines-and-mobile)) |
| Security | **Security** ([14.6](#146-global-pause-and-organization-policy): global pause, anonymous usage statistics and AI tool rules). A signed-in account also has **Two-step security**, **Browser approval**, **Login vault** (Desktop) and **Recovery key** ([14.7](#147-login-vault), [14.8](#148-two-step-security-recovery-key-and-browser-approval)). It is separate from the Account group |
| Preferences | **Notifications** ([Chapter 14](#14-permissions-approvals-and-security), including **Show AI provider outage notices** and **Show icon in the menu bar**) · **Visual effects** (**Dark mode**, screen effects **Auto / Full effects / Reduced effects**) · **Language** (you can also change it from the profile menu) |
| AI | **AI Tools** ([Chapter 7](#7-ai-models-effort-and-usage); free models in [7.5](#75-start-with-free-models-opencode)) · **System Prompt** ([Chapter 15](#15-memory-lessons-and-the-system-prompt)) · **Conversation search** (use and delete the search index, [Chapter 10](#10-manage-conversations)). [Signed in] The signed-in app also has **Browser control** (Desktop, connecting your own Chrome, [16.5](#165-browser-control)). [Organization] Organizations that use the AI browser also have **AI browser** (Desktop, [9.4](#94-hand-web-tasks-to-the-ai-browser)) |
| Desktop app | **Shortcuts** Desktop ([Chapter 19](#19-keyboard-shortcuts)) · **Network data saver** Desktop (reduce background data on tethering and metered networks) |
| Pinned at the bottom | **About Saycode** — It stays at the bottom in both General and Develop, and the app version appears on its right. It has the app version, **Check for updates**, **Release Notes**, **Troubleshooting** (**Save Diagnostics…**, **Copy Version Info**) and **Open design guide** ([Chapter 20](#20-troubleshooting-and-faq)). |

When you are signed in, these also appear: **Join another organization**, **Token usage** (usage and estimated cost by project and by model; in an organization that uses the Dashboard, use **AI token usage** on the Dashboard instead of this menu, [3.6](#36-dashboard-and-my-documents)), **Messenger channels** ([Chapter 16](#16-integrationsextensions-and-messenger-channels)), **Skills** (**Skill locks**, [15.5](#155-skill-locks)) and **Personal memory** ([15.2](#152-personalize-my-chats)). [Developer] If you turn on **Show computer and browser control settings** in **Developer feature settings**, **Computer & browser control** is added to the AI group ([16.4](#164-control-the-computer-and-browser)). The old **Connectors** menu is gone and has been merged into the **Integrations/Extensions** screen ([16.1](#161-the-integrationsextensions-screen)).

#### B.2 Develop area menus

| Group | Menu | Description |
|---|---|---|
| Development environment | **Machines** | Machine list, **Paths allowed on this PC** and **Add path**, **Register machine**, Windows Search indexing ([Chapter 17](#17-machines-and-mobile)) |
| Development tools | **Memory** | **Memory target** (the target project), **Similar session suggestions**, **Memory protection rules** ([Chapter 15](#15-memory-lessons-and-the-system-prompt)) |
| | **Extensions** | The same extension list as the Integrations/Extensions screen, with install and management ([Chapter 16](#16-integrationsextensions-and-messenger-channels)) |
| | **Terminal** Desktop | For the in-app terminal: **Terminal font** (font size and font family), **Show typing early**, **AI response status** |
| | **Developer feature settings** Desktop | Switches for hidden features (the full list is in [3.4](#34-developer-feature-settings)). It is different from **Multi-chat mode** in the profile menu (conversation tabs and split view). |
| | **Development automation** | Session event webhook, **Child conversations**, **Permission requests** (AI review), automatically continuing interrupted work, **Git actions** (generating commit messages and PR descriptions with AI), Autopilot and quality review ([11](#11-work-completion), [12](#12-work-board) and [Chapter 14](#14-permissions-approvals-and-security)) |

[Signed in] When you are signed in, the **Environment** and **Repositories** (GitHub and GitLab account connections) menus appear too.

### B.3 The lower row and upper row of the composer

| Element | Description |
|---|---|
| **Model button** (lower right of the composer, the AI logo with the model and effort such as `Opus 5.5 High`; after sending, `Claude Code · Auto`) | Choose the AI, model and effort from **one button**. The models of the saycode plan, AI accounts and Internal AI appear together in one menu, by section. → [Chapter 7](#7-ai-models-effort-and-usage) |
| **AI remaining usage** bar (next to **+** and **⋯**, the AI logo and `53%`) | Shows the remaining share of the selected AI as a bar and a number. The value changes when you change the AI (in a project it continues per AI, like `53% · —`). If a value cannot be read, the reason shows, such as `Loading`, `Check login` or `Work PC offline`. Click it to open the usage window per account. → [7.4](#74-the-ai-usage-window) |
| **saycode plan** / **Internal AI · connection name** | In a conversation that uses the saycode plan, the remaining saycode plan amount shows in place of the AI remaining usage, and clicking it opens this month's usage window. A conversation started with Internal AI shows the connection name. The bottom bar also has the organization's saycode plan remaining amount. → [7.6](#76-saycode-plan-and-internal-ai) |
| Context icon (circular, no number, left of the model button) | Appears after a Claude conversation finishes its first answer. Click it to open the percentage, the breakdown (an estimate) and **Compact conversation** ([6.3](#63-what-to-know-about-the-composer-first)). |
| **CPU & memory** [Developer] · Machine name + connection icon | Moved to the **bottom bar**. CPU & memory are on the right (left of the app version), and the machine name and connection status on the left. If you turn off **Show bottom bar** in Developer feature settings, only the machine connection status stays, in small text under the composer. → [3.5](#35-bottom-bar) |
| Narrow composer | When space runs short, things fold in this order: the AI remaining usage bar, the effort display, the microphone button and then the model name. Click or hover over the remaining usage or model button to see what folded. If the microphone folds, use **⋯** → **Voice input**. |
| **N background tasks running** | Shown above the composer while a shell or monitor started by the AI is running. Click it to **Stop** them task by task. |
| **Running without a sandbox** | Shown with the reason on project conversations that run without a sandbox (for example, on Windows) |
| Storage warning | Shown above the composer when free space on the machine's home disk is under 3 GB. Hide it for 24 hours with **X** |

| Element | Description |
|---|---|
| **Repository** toggle (top right corner of the composer) | Collapses and expands the repository tools row, such as branch and worktree. It starts collapsed, and once you expand it, it stays expanded on this device. At the left of the row you see the branch (`main`), the repository status icon, and, if there is no remote repository, **Connect repository** for the owner or **No repository connected** for anyone else. |
| Folder icon (new conversation, right of the row) | **Start folder: Project root** — starts a new conversation in a subfolder → [6.3](#63-what-to-know-about-the-composer-first) |
| Chips above the composer (`</> index.html +`, a selected-code chip, a `Terminal · 5 lines` card) | Chips that put a file, code or terminal output into your next request → [8.8](#88-attach-files-to-the-conversation) |
| **Work copy** checkbox (new conversation, right of the row) | When on, you work in a **worktree** (a copy of the working folder) used only by this conversation. With the mode button beside it choose **Create new / Use existing / Start from a PR / Start from issue**, and set the base branch with the **Base** button. [Organization] With Create new you also choose the machine to **Run on**. |
| **Bring current changes** | When the mode is **Create new**, it copies the uncommitted changes and new files in the project folder to the new worktree once. The original folder stays as it is. |
| Branch name + **PR number chip** | Click it to see **Pull**, **Push**, **Manage worktrees** and Git status. The badge shows open, merged, closed, and CI failure, and when `+N` is attached it opens the **Linked pull requests** list. |
| **Goal** | The goal set with `/goal` appears on one line, and you can use **Change goal / Clear goal**. If you stop the response, the goal is paused too, and **Resume goal** carries on. |
| **Sub-agent running** (child conversation) | Shown with the task name while child conversations created by the AI are running (for a conversation handed to another machine, the machine name is shown too). |
| **Extensions · env N · MCP M** | The number of environment variables and MCP servers an extension adds (in the new conversation options row, when you use an extension) |
| **Work completion** | A robot-icon button that appears at the right end of the row after the conversation starts → [Chapter 11](#11-work-completion) |

> [!NOTE]
> Worktrees and **Bring current changes** can be set only in **Git repository projects**, and only in **new conversations that have not been sent yet**. When you open a new conversation, the **Work copy** check you turned on last time may still be on, so check before sending. On Windows machines, snapshots, bringing in changes and moving conversations are not supported yet.

### B.4 The + menu and ⋯ menu in the composer

**+ (Add)**

| Menu | What it does |
|---|---|
| **Add files or photos** (⌘U) | Attaches files and photos. You can also drag and drop them into the composer. Up to 1 GiB in total is stored on this device, and attachments you have not sent yet are restored even if you move to another conversation or restart the app. |
| **Add folder** | Attaches a whole folder. |
| **Choose work folder** | Only in the **+** menu on the Chat start screen. Starts a Chat in an existing folder → [4.2](#42-create-documents-and-work-folders) |
| **Use browser for this request** | Shown only on organization accounts that use the browser features. It is not there in Personal use ([9.4](#94-hand-web-tasks-to-the-ai-browser)). |

**⋯ (Additional conversation options)**

| Menu | What it does |
|---|---|
| **My prompts** | Saves requests you use often and brings them back. Save what you wrote in the composer with **Save current message** → [6.5](#65-my-prompts--save-frequent-requests) |
| **Search prompts** | Searches requests you sent before and their attachment paths and puts one into the composer. On macOS, Ctrl+R works too. Clear the history with **Clear history** → **Clear all**. In a new Chat only **My prompts** and this are shown. |
| **Voice input** | Appears only when the composer is narrow and the microphone button has folded. |
| **Plan mode** | When on (a check mark), the AI makes a plan first and works after you approve it. It is only in the ⋯ menu of an **already started Claude conversation**, and it is disabled while a response is running ([6.9](#69-plan-mode--get-a-plan-first-then-start-work)). |
| **Automatic model selection (Auto Router)** | Shows whether automatic model selection is on. *Only in new conversations of a project* |
| **File checkpoints** | Records the state each time the AI changes files so you can roll back ([11.7](#117-file-checkpoints-and-commits)). *New conversations only, [Signed in], macOS and Linux machines, cannot be used with Parallel run* |
| **Set as project hub** | This conversation becomes a hub that collects the news and questions when other conversations of the same project finish (one per project). *New conversations only* |
| **Parallel run** | Starts the same request in several conversations at once so you can compare the results. You set the number of candidates and which AIs to run. *Requires a Git project + Create new worktree* |

---

<div align="center">

Have more questions? [saycode.ai](https://saycode.ai) · technical inquiries [ryan@buzzni.com](mailto:ryan@buzzni.com)

**© 2026 [Buzzni](https://buzzni.com)**

</div>
