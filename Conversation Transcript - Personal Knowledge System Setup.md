# Conversation Transcript — Personal Knowledge System Setup

**Date:** 20 July 2026
**Participants:** K. and ChatGPT
**Topic:** Understanding GitHub, and designing a personal knowledge system built on Obsidian, Git, GitHub, and OneDrive

---

## Exchange 1 — 9:16 AM

### K.

> What is GitHub?

### ChatGPT

GitHub is an online platform for storing, managing, and collaborating on software projects. At its core, it is built around a version control system called Git, which was created by Linus Torvalds.

A useful analogy is this:

- Microsoft Word stores documents.
- Google Drive stores all kinds of files.
- GitHub stores software projects and keeps track of every change ever made to the code.

Developers use it to:

- Keep a complete history of changes to their code.
- Work together without overwriting each other's work.
- Revert to previous versions if something breaks.
- Review and approve changes before they become part of the main project.
- Publish open-source software for anyone to use or contribute to.

#### The relationship between Git and GitHub

Think of it this way:

- **Git** is the engine that tracks changes on your computer.
- **GitHub** is the cloud service that hosts Git repositories and adds collaboration tools, issue tracking, documentation, code reviews, and automation.

You can use Git without GitHub, just as you can write a document without storing it in Google Drive.

#### What is a repository?

A repository (or "repo") is simply a project folder containing: source code, documentation, images, configuration files, and the complete history of every change.

For example, a repository might contain:

```
Accounting Software
├── Source code
├── User manual
├── Images
├── Database scripts
└── Complete change history
```

#### Why businesses use GitHub

Companies use GitHub because dozens or even thousands of engineers can safely work on the same software simultaneously.

GitHub helps teams: assign work, report bugs, review code, automate testing, deploy software, maintain documentation, and manage releases.

Many of the world's largest technology companies—including Microsoft, Google, OpenAI, Meta Platforms, and Amazon—use GitHub extensively.

#### Open source

GitHub is also home to millions of open-source projects. This means the source code is publicly available for anyone to inspect, learn from, improve, or build upon (subject to the project's license).

Many technologies you use every day are built from open-source software hosted on GitHub.

#### GitHub for non-programmers

Although GitHub is primarily aimed at developers, it is increasingly used for: technical documentation, books and manuals, research papers, datasets, AI models, website hosting, project management, and infrastructure configuration.

#### Why GitHub matters for AI

GitHub has become one of the world's largest repositories of programming knowledge. AI coding assistants—including ChatGPT when helping with software—often work with GitHub-hosted projects because repositories provide: complete source code, documentation, issue discussions, examples, and release histories.

#### Ownership

GitHub was founded in 2008 and was acquired by Microsoft in 2018 for US$7.5 billion.

For someone with your background in strategy, operating partnerships, and technology businesses, GitHub is also valuable beyond coding. It provides a window into how software companies actually build products: you can assess engineering activity, release cadence, contributor engagement, issue resolution, and overall project health. Those signals can be useful when evaluating technology companies, conducting due diligence, or assessing execution capability.

---

## Exchange 2 — Designing the Knowledge System

### ChatGPT

I think this is an excellent candidate for a Project, because we're going to build something that will evolve over months and years rather than solve in a single conversation.

I would not start by installing software. I'd start by designing the foundation correctly. A good knowledge system is much harder to redesign after you've accumulated thousands of notes.

#### The end goal

```
┌─────────────────────────────────────────┐
│             Your Knowledge              │
└─────────────────────────────────────────┘
                 │
        Obsidian Vault
                 │
           Git Repository
                 │
      Private GitHub Repository
                 │
            OneDrive Sync
                 │
      Windows Search + AI + Word
```

Every note exists once. Every change is preserved. Every published report points back to its source material.

#### Phase 1 – Foundation (this week)

We'll install and configure:

1. **Git** — version history, recovery, branching, backup
2. **GitHub** — private cloud backup (eventually `kamande/Knowledge`)
3. **Obsidian** — your working knowledge base
4. **VS Code** — editing Markdown, Git integration, searching, terminal, extensions

Even if you continue writing mainly in Obsidian, VS Code is an excellent companion for bulk edits, Git operations, and scripting.

#### Folder structure

Instead of creating folders ad hoc, I'd create something like:

```
Knowledge
├── 01 Inbox
├── 02 Daily Notes
├── 03 Companies
├── 04 People
├── 05 Meetings
├── 06 Projects
├── 07 Legal
├── 08 Investments
├── 09 Properties
├── 10 Frameworks
├── 11 Reading
├── 12 Templates
├── 13 Published
├── 14 Archive
├── Assets
└── Attachments
```

Notice that nothing says Twiga. **Twiga becomes a page, not a folder.**

#### Company template

Every company begins identically:

```
Twiga Foods
├── Overview
├── Timeline
├── Business Model
├── Ownership
├── Leadership
├── Financials
├── Customers
├── Competitors
├── Risks
├── My Assessment
├── Open Questions
├── Documents
├── Meetings
└── Related Notes
```

No reinventing.

#### Legal template

```
Matter
├── Background
├── Timeline
├── Facts
├── Evidence
├── Correspondence
├── Research
├── Court Documents
├── Risks
├── Strategy
└── Next Steps
```

Again — same structure, every matter.

#### Published documents

Instead of just `Operating Partner Report.docx`, we'll have:

```
Operating Partner Report
├── Purpose
├── Audience
├── Source Notes
├── Drafts
├── Word Document
├── PDF
├── Presentation
└── Version History
```

#### Git workflow

Every evening:

```
git add .
git commit
```

Example commit messages: "Added Equity analysis", "Updated Twiga notes", "Completed statutory demand research".

Git remembers forever.

#### GitHub, OneDrive, AI

- **GitHub:** We'll make the repository private. Nobody sees anything.
- **OneDrive:** We'll point OneDrive at the Knowledge folder so every machine stays synchronized.
- **AI:** Eventually you'll ask questions like *"Compare every agricultural investment I've analysed"*, *"Which CEOs have I met twice?"*, or *"Show all statutory demand cases"* — and the answers come from your repository.

#### One architectural improvement

I'd introduce a **"Sources" layer** that sits underneath everything. Instead of only storing your conclusions, we'd preserve the raw material they came from:

```
Knowledge
├── Companies
│   └── Twiga
│       ├── Research
│       ├── Meetings
│       └── Published
└── Sources
    ├── PDFs
    ├── Emails
    ├── Articles
    ├── Images
    ├── Audio
    └── Transcripts
```

Then every conclusion in your notes can point back to the evidence that supports it. That makes the system much more valuable over time.

#### Execution plan

Run it like an engineering implementation with clear milestones:

**Sprint 1 (2–3 hours)**
- Install Git
- Install GitHub Desktop (optional but beginner-friendly)
- Create your GitHub account (or use your existing one)
- Install Obsidian
- Install VS Code
- Create the `Knowledge` folder
- Initialize the Git repository
- Make the first commit
- Push to a private GitHub repository

**Sprint 2**
- Build the vault structure
- Create templates for companies, legal matters, meetings, projects, and people
- Configure Obsidian (Daily Notes, Templates, backlinks, tags)

**Sprint 3**
- Migrate one real project (for example, one company analysis or one legal matter)
- Refine the structure based on actual use

**Sprint 4**
- Automate routine tasks (Git commits, backups, document generation where appropriate)

#### Recommendation

Use ChatGPT Projects for the design, documentation, and long-term context, and Codex for the hands-on implementation inside your repository. That gives us a genuine engineering workflow: design the architecture in the Project, while Codex creates folders, writes templates, initializes Git, configures the repository, and maintains it as it grows.

We can build something that eventually feels less like a note-taking system and more like your own private, searchable institutional memory.

---

## Exchange 3 — Moving to Implementation

### K.

> I want to implement now, not theorize about it. What are the steps. Can we start a codex session that can start setting these things up?

### ChatGPT

Yes. And this is where I think we should change gears. Up to now we've been designing. From this point on, I'd actually move the implementation into a Codex task, because it can create the files, configure Git, and build the repository rather than merely describing it.

#### Step 0 – What we'll use

- Windows 11 (your Surface Laptop Studio 2)
- OneDrive
- Git
- GitHub
- Obsidian
- VS Code
- Codex

Nothing else initially.

#### Step 1 – Create a Project

In ChatGPT: **New Project**
- Name: *Personal Knowledge System*
- Description: *Building a long-term knowledge repository using Obsidian, Git, GitHub and OneDrive.*

Move this conversation into that Project (or continue there if your interface allows).

#### Step 2 – Open a Codex session

Inside the Project, start a new Codex session. Codex can work with a real directory instead of discussing one abstractly.

#### Step 3 – Give Codex access

Point it to a folder such as:

```
C:\Users\<your-user>\OneDrive\Knowledge
```

If the `Knowledge` folder doesn't exist yet, create it first.

#### Step 4 – First prompt to Codex

> Create a complete Obsidian vault in this folder. Initialize Git. Create a professional folder hierarchy suitable for strategic consulting, investment research, legal matters, meetings, companies, operating partnerships, templates and published reports. Configure the repository for GitHub. Create README documentation explaining the structure.

#### Step 5 – Let it work

Codex should create:

```
Knowledge
├── README.md
├── .gitignore
├── Templates
├── Companies
├── People
├── Projects
├── Legal
├── Meetings
├── Published
├── Archive
└── Assets
```

It can also initialize Git.

#### Step 6 – GitHub

Then ask Codex:

> Create a private GitHub repository named Knowledge and connect this local repository to it.

If it has authenticated access to GitHub, it can perform that setup. If not, it can prepare everything locally and prompt you only for the authentication step.

#### Step 7 – Configure Obsidian

> Configure this vault for best-practice use with backlinks, templates, daily notes and useful core plugins.

#### Step 8 – Build templates

> Create standard templates for: Company, Meeting, Legal Matter, Operating Partnership, Investment, Person, Property, Published Report.

#### Step 9 – Import existing work

Point Codex at one folder containing your existing reports. It can organise them, rename consistently, create index pages, and link them into the knowledge base.

#### An improvement to the plan

Rather than one repository called `Knowledge`, create a workspace that can grow without becoming cluttered:

```
OneDrive
└── Knowledge Workspace
    ├── Vault        (Obsidian)
    ├── Documents    (Word)
    ├── PDFs
    ├── Templates
    ├── Scripts
    ├── Archives
    └── Git
```

That separation keeps the Git-tracked knowledge distinct from generated documents and large binary files, while still allowing cross-links where needed.

#### One important limitation

ChatGPT cannot launch a Codex session or take control of your PC from a chat. ChatGPT and Codex are separate working environments, and it cannot directly access your OneDrive, local disk, or GitHub account unless you're using a Codex environment that you've explicitly connected and authorized.

Once you open a Codex session and grant it access to your project folder, it can perform the hands-on setup discussed. ChatGPT helps with the prompts and the architecture; the actual file creation and configuration happen in the Codex session with the permissions you grant it.

---

*End of transcript.*
