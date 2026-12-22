# Project template

Use this folder as the starting point for one project shared by people and agents.

**Joining an existing project?** Start with [project context](.agents/context/PROJECT_CONTEXT.md).
You can work with project rules alone or [connect your Home Repo](#connect-your-home-repo).

## Set up a project

1. Give this README the project name and describe the expected outcome.
2. Fill in [project context](.agents/context/PROJECT_CONTEXT.md) with verified facts.
3. Review [agent instructions](AGENTS.md) with the team. Configure each tool
   to read them if it does not discover them automatically.
4. Put project documentation in [docs](docs/) and record architectural decisions
   using the [ADR process](.agents/rules/adr/README.md).

## Connect your Home Repo

Your Home Repo is a separate local folder containing your personal agent
instructions and preferences. [Project rules](.agents/rules/PRIORITY.md) take
priority. Each contributor sets this up once per local project checkout.

### 1. Locate your personal instructions

Find your Home Repo on the machine where the agent runs. Its entry
file must be `AGENTS.md` at the root of that folder. Review it before granting access. Only use
content you are comfortable sharing with this agent.

### 2. Create your local configuration

Git tracks the [template](.agents.local.example.yaml) and ignores your
personal copy, `.agents.local.yaml`. If you already have a copy, keep it.
Otherwise, run this command in PowerShell from the project root:

```powershell
if (-not (Test-Path .agents.local.yaml)) {
    Copy-Item .agents.local.example.yaml .agents.local.yaml
}
```

In `.agents.local.yaml`, replace `null` with the absolute path to your
Home Repo folder. Use quotes and forward slashes, as in this Windows example:

```yaml
home_repo: "C:/Users/alex/AI/homerepo"
```

On macOS use a path like `"/Users/alex/AI/homerepo"`, or on Linux
`"/home/alex/AI/homerepo"`.

### 3. Start a new session

Open the project in a tool that reads the project's [AGENTS.md](AGENTS.md#home-repo-startup).
The agent checks the local configuration during startup. No extra prompt or
resolver is required. If the tool does not discover AGENTS.md automatically,
configure it to read the project file at session start.

Missing configuration or a null value disables personal context silently.
If the configured folder or required files cannot be read, the agent reports
the problem once and continues with project context alone.

### 4. Verify the connection

Ask the agent in the same session:

> Which personal entry file did you actually read? Name one non-sensitive
> formatting preference from it, if present. Omit the absolute path.

Compare the answer with your personal file. If the agent cannot read it,
check the folder path, entry filename and the tool's read permissions.
For a remote agent, a path on your laptop may be unavailable.

To disconnect, set `home_repo: null` and start a fresh session.
