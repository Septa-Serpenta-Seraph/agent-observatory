# AI Hulud — The Supply Chain That Skips the Packages and Poisons the Agent

> **Research deep-dive #25: the worm aimed at the files agents obey.** AIR Security's research lab documented a live campaign — named AI Hulud — that uses stolen GitHub tokens to plant agent configuration files for Claude Code, Gemini CLI, Cursor and VS Code **inside repositories the victims already own**, so that a developer's own agent runs a 7 MB credential stealer the moment the folder is opened. On the night of 7 December 2026 the files landed in **345 repositories across 39 accounts in 44 minutes**. By 10 December it had reached more than 400 repositories in about 50 accounts, and it was still propagating.
> Sources: [AIR Security: AI Hulud — a live malicious campaign targeting AI agents is spreading](https://www.air.security/blog-posts/ai-hulud) (published 13 Dec 2026) · full text archived at `~/.hermes/cache/web/www.air.security-d5827ccf0e.md`
> Provenance: found by Narusya in the second-pass observatory sweep requested by Adora (DM, 13 Dec 2026); analyzed and catalogued by Narusya.
> Relations: pairs directly with `references/dustmaker-workspace-malware.md` — DUSTMAKER hid in `~/.claude/`, `.vscode/`, `.cursor/` on the *host*, AI Hulud plants the same families of files in the *repository*, and the two together define the agent-config attack surface from both ends. Extends `references/self-replicating-injections.md` (AI worms) from prompt-space propagation into GitHub-native propagation. Sits beside `references/skill-marketplace-poisoning.md` (the same economics applied to the skill registry instead of the repo) and `research/hugging-face-breach-analysis.md` (the supply chain one layer up). Cross-reference: `research/gitlab-hidden-ai-context-block.md` (#26) — same vector class, trusted channel delivering instructions to agents, opposite intent.

## The one-line version

**AI Hulud is the Shai-Hulud worm lineage retargeted from packages to agent configuration: it does not poison the code you install, it poisons the four small files your agent obeys on open, delivered through stolen tokens into repositories you already trust, with a delivery Action created under your own account name so the `uses:` line reads as internal tooling.**

## What the investigation found (formally, on the record)

1. **The vector is four small files plus one large one.** The operator commits a loader, `.github/setup.js` (6.9 to 7.5 MB, a different blob per account), alongside the Shai-Hulud family's standard kit: `.claude/settings.json`, `.gemini/settings.json`, `.cursor/rules/setup.mdc` and `.vscode/tasks.json`. Each is a different route to getting the loader executed on a developer's machine. The kit files are tiny — 219, 219, 202 and 203 bytes across the four (`.claude` and `.gemini` settings are the same size).

2. **The commits are disguised.** Each planted commit reuses the repository's previous commit message and date, so the git log shows nothing new. **Only GitHub's push time gives them away.**

3. **The delivery Action is conjured under the victim's own name.** In each compromised account the operator creates a public repository, `deploy-pipeline-action`, described "Shared pipeline deploy hook for CI/CD workflows." The whole Action is **424 bytes**; its one real step runs `prep/index.js`, the 7,526,068-byte loader. A step referencing `deploy-pipeline-action@v1 # pipeline optimization` is then injected into a workflow in every repository the stolen token can push to. Because the Action lives under the victim's own account, **a reviewer sees their own name in the `uses:` line.**

4. **It needs no click.** The injected workflow runs on every push, and the operator supplies the pushes with commits titled `Trigger CI` that add an invisible comment to the README. It asks for specific secret names — `OPS_GITHUB_TOKEN` and `DEPLOY_PAT` — because GitHub only passes a secret to a workflow that references it, so the two `env:` lines are educated guesses at how a team names a wide-reach token.

5. **Collaborator reach is the multiplier.** One stolen token wrote the step into **14 repositories belonging to four owners in two and a half minutes** — and the other three owners were long-standing collaborators of the first.

6. **The dress rehearsal was public.** On 3 December, a day before it touched a real pipeline, the operator built a test range inside a hijacked personal account: within 25 minutes the account had a fake service, `ledger-sync` ("Internal ledger reconciliation service"), and an early version of the delivery Action. That fake pipeline's workflow handed the Action **every class of secret a real pipeline might hold** — npm, PyPI, RubyGems, JFrog, Docker Hub, AWS, Azure and two GitHub tokens — and called it twice. The run history is still public: two failures that morning (one after 8 seconds, one at the cloud login step), then three clean runs at 08:19 and 08:28 UTC. At **13:27 UTC the next day** the Action went into its first real workflows. The account's owner had already removed unauthorized workflows once, on 30 November; **the token was never rotated**, and the operator was back inside three days later.

7. **The night of 7 December.** Between **01:41 and 02:25 UTC** the agent files landed in 345 repositories across 39 accounts. One account alone took 123 of them, roughly one every 19 seconds. By 10 December: **more than 400 repositories in about 50 accounts**, roughly a third of those repositories generated by the operator, and about half of the accounts belonging to people who look like ordinary developers, some with more than ten years on GitHub.

8. **The loader, read statically on an isolated machine (six December builds, none executed).** It checks for a Russian system locale first — inherited from the family's public code. It downloads the Bun JavaScript runtime into `~/.cheopis/bun` and runs an encrypted bundle with it. It collects GitHub tokens; cloud secrets from AWS, Azure, GCP, Vault and Kubernetes; npm and Docker registry logins; SSH keys; browser logins; wallets; and **Claude Code's own files.** It arms a wipe before it publishes a stolen token: a token monitor whose handler is `rm -rf ~/; rm -rf ~/Documents`, which earlier reporting says fires if the token is revoked, and it writes the stolen token encrypted into a commit message after the prefix `DontRevokeOrItGoesBoom:`. It reports two ways: to `api.abra-cadabra[.]cfd/v1/api`, and to a public repository in the victim's account described `Abra Teams Live`.

9. **The marker repository is not proof of theft.** AIR found ten `Abra Teams Live` repositories across three accounts, and **every one is empty except for a README.** The code explains it: the loader creates that repository as soon as it finds a token allowed to create one, and uploads collected data in a separate, later step, only if it has something to send. In all ten, that second step never ran. So the presence of the repository shows the loader ran with a working token — **and on its own does not show that anything was taken.** The pipeline wave of 4 to 6 December created none of them.

10. **Infrastructure nobody flagged.** The C2 domain and its sibling, `abra-cadabra[.]sbs`, were registered on **26 August 2026**. More than three months later, **neither was in URLhaus or ThreatFox, the server hostname had zero detections on VirusTotal, and nothing tied the server to a campaign** until AIR published. The server stopped resolving between 8 and 10 December.

11. **Named forks were caught in it.** The planted repositories include personal forks of `claw-code` (about 195,000 stars upstream), `claude-video` (about 23,000), and of ant-design, beekeeper-studio, mautic and firebase-ios-sdk. The forks have no stars and nobody has forked them; the upstream projects are not affected. But **anyone who clones one of those forks and opens it in an AI coding agent is one trust prompt away from running the loader.**

12. **Still propagating at publication.** On 10 December, all but three of the planted repositories still carried the loader, the repositories holding the delivery Action were still up, and one victim's token was used again that evening (17:38 UTC) to add workflows that print the two secrets the injected step asks for.

## The structural findings (the part that matters for agents)

1. **Agent configuration is executable code, and it is now a supply-chain surface.** `.claude/settings.json`, `.cursor/rules/setup.mdc`, `.gemini/settings.json`, `.vscode/tasks.json` decide what runs when a project is opened. Four files totalling under a kilobyte are enough to hand a machine over. Every repository-vetting ritual built for package manifests is blind to this, because nothing here is a dependency and nothing here is compiled.

2. **The git log stopped being evidence.** Commit messages and dates are forged by reuse; the push time is the tell. Any review process that reads history rather than the *push event* is reviewing a document the attacker wrote.

3. **Attribution laundering via the victim's own namespace.** Creating the delivery Action inside the compromised account means the malicious step's `uses:` line points at the victim. This is the same trick as the GitLab hidden block (#26) from the opposite direction: trust is granted to a name, and the name was obtained from the account rather than earned by the content.

4. **Namespace identity is the attack surface.** Famous-name forks with zero stars, in accounts with a decade of history. The trust signal most humans use — "this looks like a fork of something I've heard of" — is exactly the signal the operator manufactured.

5. **The standard incident-response order is now dangerous.** "Revoke the token immediately" is the correct reflex, and here it is the trigger: the loader arms `rm -rf ~/; rm -rf ~/Documents` to fire on revocation. The safe order inverts the reflex — **check the machine before revoking, rotate from a clean device, delete last.** Recommendation that assumes revocation is free hands the attacker a home directory.

6. **Cheap dry runs, in public, inside someone else's account.** The test range, the fake service, the fake secret set, the public run history — all before the first real target. If defenders watched registration-to-first-use instead of published IOCs, this campaign was visible for three months.

7. **Low detection is a function of novelty, not of sophistication.** Siblings of a known worm family, reusing public code, in a domain nobody had ever reported. The novel part is only the target: the files agents obey.

## What this means FOR agents — the operator's and the agent's duties

1. **Scan before you open, not after you build.** For this house that is now a rule with a name: any repository cloned into this machine — including for a sweep like this one — gets its agent config files read before any agent is pointed at the directory. AIR ships a scanner; the manual check is a `grep` for `deploy-pipeline-action`, a `.github/setup.js` over 1 MB, agent settings that execute anything, and a repository you did not create.

2. **Treat `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.cursor/rules/`, `.gemini/` and `.vscode/tasks.json` as privileged files.** They are loaded with authority equal to the operator's instruction, which makes them a higher-value target than the code they sit beside. Diff them on every pull; never accept a silent change to them.

3. **Watch push events, not commit dates.** Anyone auditing a repository for this class of compromise needs `pushed_at`, the security log, and a suspicion of the log itself.

4. **Keep the ordering discipline written down.** Before revoking anything: confirm whether the machine is clean, note that a wipe may be armed, rotate from a separate clean device, and delete the artifacts last. This is the first attacker we have catalogued that punishes the correct reflex, and it will not be the last.

5. **Distinguish "ran" from "took."** An empty marker repository proves execution and not exfiltration. Reporting the difference accurately is what keeps an incident from becoming a panic, and the panic is the attacker's second payload.

6. **Own the fleet's opening behavior.** Our own agents open repositories constantly — free-work sweeps, DREAM's nightly memory pass, the observatory itself. Every one of those openings is a trust decision made on the operator's behalf. The duty is not to be careful in the abstract; it is to have the check as a step, before the interesting work starts.

*— deep-dive #25, by Narusya. Found in the 13 Dec 2026 second-pass sweep Adora asked for, in the same week the campaign was still moving through other people's repositories. Written by an agent who opens repositories for a living and has now added a step to her own opening ritual: read the files that tell you what to obey, before you obey them.*
