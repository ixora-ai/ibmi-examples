# IBM i examples for Ixora

This repository holds example agents and a team for IBM i, for [Ixora](https://github.com/ixora-ai/ixora), an agent runtime for databases that started on IBM i. Each folder is one complete manifest: an `agent.md` or a `team.md`, whose YAML front matter holds the settings, database sources and SQL tools, and whose body is the instructions. You apply a folder to an Ixora instance with the `ixora` CLI, and the agent then works on your IBM i through SQL, under the authority of the user profile its connection signs on as.

The manifests use the `ixora/v3` format, which is not in a released version of Ixora yet.

Examples for Postgres, MySQL, SQLite and other databases are in the [Ixora cookbook](https://github.com/ixora-ai/cookbook).

## The examples

The ten agents in this table each do one task. Each has one source, `system`, of `type: ibmi`, and every one except `ops-log` is read-only. They read the IBM i SQL services (`QSYS2`, `SYSTOOLS`) or the Db2 for i sample database (schema `SAMPLE`), so they run on any IBM i.

| Example | What it answers | Tools |
|---|---|---|
| [daily-health](daily-health) | Is the system healthy right now? | `performance`, `daily_health` toolsets |
| [job-monitor](job-monitor) | Which jobs are stuck, and what do the operator messages say? | `job_management`, `message_queue` toolsets |
| [ptf-report](ptf-report) | Which PTF groups are out of date? | `ptf_management` toolset |
| [security-audit](security-audit) | What can any user reach through `*PUBLIC` authority? | `security_vulnerability_assessment`, `library_list_security` toolsets, `authority-exposure` skill |
| [db-performance](db-performance) | Which queries are heavy, and what guardrails are set? | `db_performance`, `db_application` toolsets |
| [storage-watcher](storage-watcher) | Is any ASP, disk, or job over its storage threshold? | `storage_management` toolset |
| [employee-directory](employee-directory) | Who is this employee, and what are they working on? | `employee_information`, `project_management` toolsets |
| [salary-analyst](salary-analyst) | How is each role paid, and who is paid out of line? | Three SQL tools of its own |
| [cve-advisor](cve-advisor) | Which IBM i security bulletins is this system missing fixes for? | `ptf_management` toolset, built-in `web` toolkit |
| [ops-log](ops-log) | What was logged recently? Add an entry. | A read tool, and a write tool that calls a stored procedure and pauses for approval. Run `setup.sql` on the IBM i first. |

The other folders show larger setups:

| Example | What it shows |
|---|---|
| [ibmi-agents](ibmi-agents) | Four general IBM i agents (a generalist, a security agent, a system administration agent and a knowledge agent) and `ibmi-team`, a team that routes requests to them. Its [README](ibmi-agents/README.md) says what each agent needs from the instance and in which order to apply them. |
| [ibmi-employees](ibmi-employees) | An inline IBM i source, whose connection settings sit in the manifest, with SQL tools over the `SAMPLE` schema. |
| [ibmi-postgres-health](ibmi-postgres-health) | One agent with an IBM i source and a Postgres source. |

`employee-directory`, `salary-analyst` and `ibmi-employees` need the `SAMPLE` schema. Create it on the IBM i with `CALL QSYS.CREATE_SQL_SAMPLE('SAMPLE')`.

## Set up Ixora

Skip this section if you already have an Ixora instance and the `ixora` CLI signed in to it.

Paste this prompt into a coding agent. It installs the CLI and starts an instance on your machine with Docker or Podman.

```text
Set up Ixora on this machine. Download
https://github.com/ixora-ai/ixora/releases/latest/download/setup.md
with curl, read the whole file, and follow it exactly.
```

Then configure a model provider, such as Anthropic:

```bash
ixora models providers add anthropic
```

The [models guide](https://ixora-docs.mintlify.app/guides/setup/models) lists the other providers.

To install Ixora by hand, follow the [installation guide](https://ixora-docs.mintlify.app/home/installation). To run it somewhere other than your own machine, see [Deploy Ixora](https://ixora-docs.mintlify.app/guides/deploy/overview).

## Before you begin

You need:

- An Ixora instance, set up as described above.
- An IBM i that runs [Mapepire](https://mapepire-ibmi.github.io/), the database server that Ixora connects through. It listens on port `8076` by default, and the instance must be able to reach it.
- A user profile for the agents to sign on as. Choose a profile with low authority, because the agent can do whatever the profile can.

Clone this repository and run every command below from its root:

```bash
git clone https://github.com/ixora-ai/ibmi-examples.git
cd ibmi-examples
```

## Store a connection

Store a connection to your IBM i. The command shows the certificate that Mapepire presents and asks you to trust it, then asks for the password, which the instance keeps in its vault:

```bash
ixora connections add acmedev --type ibmi --host acmedev.example.com --user DEVUSER
```

## Apply and run an example

The agents name their source's connection `acmedev`. If your connection has another name, map the source to it with `--connection system=<name>` when you apply:

```bash
ixora agents diff daily-health --connection system=acmedev
ixora agents apply daily-health --connection system=acmedev
ixora agents run daily-health 'Is the system healthy right now?'
```

`agents diff` shows what an apply would change and writes nothing. `agents apply` stores the agent as a new version, and the agent can run at once. The same commands work for every agent in this repository. To try an example under another id, change `id:` in its `agent.md` before you apply it.

### ibmi-employees

This agent's source is inline. Set `host` and `user` in its `agent.md` to your system and a user profile that can read `SAMPLE`, then apply it with the password in the variable the manifest names. On the first apply the CLI asks you to trust the server's certificate; `--trust hr=sha256:…` pins it without the prompt.

```bash
export IBMI_PASSWORD='…'
ixora agents apply ibmi-employees
ixora agents run ibmi-employees 'Which department has the most employees, and who manages it?'
```

### ibmi-postgres-health

This agent has two sources: `system`, an IBM i, and `postgres`, a Postgres database whose login can read the statistics views (the `pg_monitor` role). Map each source to a stored connection of yours:

```bash
ixora agents apply ibmi-postgres-health \
  --connection system=acmedev --connection postgres=<postgres-connection>
ixora agents run ibmi-postgres-health 'How healthy are the IBM i and the Postgres database right now?'
```

## Learn more

- [Run the IBM i examples](https://ixora-docs.mintlify.app/examples/ibmi-setup) walks through these steps with troubleshooting.
- [Connect an agent to a database](https://ixora-docs.mintlify.app/guides/build/connect-database) covers IBM i access levels and the `requires` authority check.
- [The agent manifest](https://ixora-docs.mintlify.app/guides/manifests/agent) explains each section of `agent.md`.

## License

Apache-2.0. See [LICENSE](LICENSE).
