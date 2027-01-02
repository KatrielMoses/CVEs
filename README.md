# katriel-moses/cves

This is where I publish security advisories for vulnerabilities I find and responsibly disclose in open source projects.

Every CVE here was found through manual source code auditing, reproduced with a working proof of concept, privately reported to the maintainer, and published once the CVE is public. If no fixed release exists yet, the writeup says so. A few findings were published without a CVE ID because the vendor did not reply before the 120-day disclosure deadline. They are listed in a separate table. No surprise drops, no drama. Just clean responsible disclosure.

---

## Who I am

I'm Katriel Moses, an independent security researcher. I audit open source projects in my spare time, purely because I enjoy it and because I think the people building free software for the rest of us deserve to know when something is wrong with it.

So far I've audited 11 open source projects ranging from smaller tools to projects with over 20k GitHub stars, used by thousands of people daily. Across those audits I've found and reported 5 remote code execution vulnerabilities, most of them the result of chaining multiple lower-severity issues together to reach full command execution. That's the kind of thing automated scanners miss entirely.

---

## What I do and why

Open source projects are the backbone of a huge amount of software that people trust without thinking twice about it. The developers building these projects are often doing it for free, in their own time, and security audits are expensive and most small to mid-sized projects will never get one.

I want to change that, at least a little. My audits are free, no strings attached, with one condition: the project has to be open source.

When I audit a repo I go through the source code manually, looking for logic flaws, unsafe patterns, and vulnerabilities that can be chained into something serious. I write working proof-of-concept exploits for everything I find, report privately with full details, and work with the maintainer through to the fix. Once the CVEs are public, I publish the writeups here.

At the end of the audit, I also provide a certificate confirming that the project has been reviewed and that all identified vulnerabilities have been addressed, something maintainers can point to as proof that someone looked, found issues, and they got fixed.

---

## What you get out of it

- A full manual source code security audit at no cost
- Private disclosure with detailed reproduction steps for every finding
- CVEs filed and GHSA advisories published once fixes are live
- A certificate of security audit you can reference in your README or documentation
- The ability to tell your users that your project has been independently audited

---

## How it works

1. Reach out with a brief description of your project
2. I'll confirm I can take it on
3. I typically complete the audit within a weekend, two at most
4. Findings go to you privately with full details and working PoCs
5. You patch at your own pace. I'm happy to review the fix too
6. Once everything is resolved, CVEs get assigned and advisories go public here

The whole process is collaborative. I'm not here to embarrass anyone, I'm here to help.

---

## Completed audits

| Project | Stars | Findings | Status |
|---------|-------|----------|--------|
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud), statusline plugin | ~20k | 5 (2 High, 3 Medium) | CVEs assigned |
| [tickstep/aliyunpan](https://github.com/tickstep/aliyunpan), Alibaba Cloud Drive CLI client | ~5k | 8 (2 Critical, 4 High, 2 Medium) | CVEs pending |
| [nsf/gocode](https://github.com/nsf/gocode), Go autocompletion daemon for Vim/Neovim/Emacs | ~5k | 5 (2 Critical, 3 High) | CVEs pending |
| [achristmascarl/rainfrog](https://github.com/achristmascarl/rainfrog), terminal database management tool | ~5k | 5 (5 High) | CVEs pending |
| [aaPanel/BaoTa](https://github.com/aaPanel/BaoTa), BaoTa Linux server panel | ~4.4k | 2 (2 High) | CVEs pending |
| [xubiaolin/docker-zerotier-planet](https://github.com/xubiaolin/docker-zerotier-planet), self-hosted ZeroTier planet server | ~3.9k | 5 (1 Critical, 4 High) | CVEs pending |
| [Fredolx/open-tv](https://github.com/Fredolx/open-tv), cross-platform IPTV app | ~3.5k | 6 (1 Critical, 1 High, 4 Medium) | CVEs pending |
| [urwid/urwid](https://github.com/urwid/urwid), Python console UI library | ~3k | 3 (2 High, 1 Medium) | CVEs pending |
| [xyproto/algernon](https://github.com/xyproto/algernon), pure-Go web server with Lua scripting | ~3k | 4 (1 Critical, 3 High) | ✅ Patched in v1.17.6, CVE-2026-43982 in v1.18.0 |
| [Cp0204/quark-auto-save](https://github.com/Cp0204/quark-auto-save), Quark cloud drive auto-save tool | ~2.3k | 2 (1 High, 1 Medium) | CVEs assigned |
| [JuliusBrussee/cavekit](https://github.com/JuliusBrussee/cavekit), build orchestration plugin | growing | 5 (3 Critical, 2 High) | CVEs pending |

---

## Published CVEs

| CVE | Project | Severity | Summary |
|-----|---------|----------|---------|
| [CVE-2026-9317](./nango/CVE-2026-9317.md) | nango | Critical | The runner executes JavaScript from anyone who reaches its port; the fix must be switched on |
| [CVE-2026-9318](./tablib/CVE-2026-9318.md) | tablib | Medium | Stored XSS via sheet names in the HTML export of an imported workbook |
| [CVE-2026-9323](./urwid/CVE-2026-9323.md) | urwid | Critical | Session IDs of the web display readable in /tmp and made with a weak generator, session hijacking |
| [CVE-2026-10130](./queryweaver/CVE-2026-10130.md) | queryweaver | High | Signup with an existing email address returns a session for that account |
| [CVE-2026-10142](./kafka-python/CVE-2026-10142.md) | kafka-python | High | Unchecked frame length lets a malicious broker exhaust memory or stall the client |
| [CVE-2026-10143](./kafka-python/CVE-2026-10143.md) | kafka-python | High | Unlimited SCRAM iteration count lets a malicious broker freeze the client |
| [CVE-2026-10144](./rsbuild/CVE-2026-10144.md) | rsbuild | High | Command injection on macOS through the server.open URL |
| [CVE-2026-43981](./algernon/CVE-2026-43981.md) | algernon | High | Race condition in handle() shared LState, DoS under concurrent load |
| [CVE-2026-43982](./algernon/CVE-2026-43982.md) | algernon | High | Path traversal file write via savein(), arbitrary write outside web root |
| [CVE-2026-45228](./quark-auto-save/CVE-2026-45228.md) | quark-auto-save | Medium | Stored XSS via System Configuration (push_config keys) |
| [CVE-2026-45229](./quark-auto-save/CVE-2026-45229.md) | quark-auto-save | High | Mass assignment via POST /update leading to credential takeover |
| [CVE-2026-47090](./claude-hud/CVE-2026-47090.md) | claude-hud | Low | Terminal injection via OSC 8 hyperlinks using unsanitized cwd/branchUrl values |
| [CVE-2026-47091](./claude-hud/CVE-2026-47091.md) | claude-hud | Medium | Path traversal via transcript_path allows arbitrary local file read |
| [CVE-2026-47092](./claude-hud/CVE-2026-47092.md) | claude-hud | High | COMSPEC env var hijacking leads to arbitrary command execution on Windows |
| [CVE-2026-48546](./kana-dojo/CVE-2026-48546.md) | kana-dojo | High | Code execution in the issue workflow via messages.cjs |
| [CVE-2026-48547](./kana-dojo/CVE-2026-48547.md) | kana-dojo | High | Command injection in the release workflow via patchNotesData.json |
| [CVE-2026-49120](./medplum/CVE-2026-49120.md) | medplum | Medium | SSRF via FHIR Subscription endpoints lets a project member reach internal hosts |
| [CVE-2026-50112](./cloudstack/CVE-2026-50112.md) | cloudstack | Critical (Apache rating) | Command execution on KVM hosts and SSRF via metalink templates |
| [CVE-2026-53776](./perry/CVE-2026-53776.md) | perry | Critical | jwt.verify() accepts expired tokens because the expiry check is turned off |
| [CVE-2026-53777](./perry/CVE-2026-53777.md) | perry | High | Path traversal in perry publish lets a malicious build server write files anywhere |
| [CVE-2026-53779](./webp_server_go/CVE-2026-53779.md) | webp_server_go | High | Encoded backslash path traversal on Windows reads files outside the image folder |
| [CVE-2026-53970](./zerobrew/CVE-2026-53970.md) | zerobrew | High | Source builds use resources and patches without checking their SHA-256 |
| [CVE-2026-53975](./openchamber/CVE-2026-53975.md) | openchamber | Critical | Unauthenticated command execution via /api/fs/exec |
| [CVE-2026-53976](./openchamber/CVE-2026-53976.md) | openchamber | Critical | Arbitrary file read via allowOutsideWorkspace |
| [CVE-2026-53977](./openchamber/CVE-2026-53977.md) | openchamber | High | Unauthenticated server shutdown, even with a password set |
| [CVE-2026-53980](./wish/CVE-2026-53980.md) | wish | High | Path traversal in the git middleware, access to repositories outside the served folder |
| [CVE-2026-53983](./ground-station/CVE-2026-53983.md) | ground-station | Critical | Unauthenticated persistent blind SSRF via the orbital source URL |
| [CVE-2026-53984](./ground-station/CVE-2026-53984.md) | ground-station | High | Unauthenticated database wipe and replacement via full_restore |
| [CVE-2026-53985](./ground-station/CVE-2026-53985.md) | ground-station | High | Unauthenticated denial of service via the restart command |
| [CVE-2026-53988](./dockhand/CVE-2026-53988.md) | dockhand | Critical | Git webhooks without a secret let anyone redeploy a stack, root on the host with push access |
| [CVE-2026-53989](./dockhand/CVE-2026-53989.md) | dockhand | Medium | Open redirect in the OIDC login |
| [CVE-2026-57510](./superplane/CVE-2026-57510.md) | superplane | High | Missing organization checks let a user read and change workflow runs of another organization |
| [CVE-2026-57511](./superplane/CVE-2026-57511.md) | superplane | Medium | Line breaks in an event title inject headers into notification emails |
| [CVE-2026-57530](./milkdown/CVE-2026-57530.md) | milkdown | Medium | Stored XSS via javascript: links |
| [CVE-2026-57531](./milkdown/CVE-2026-57531.md) | milkdown | Medium | DOM XSS on paste in the emoji plugin |
| [CVE-2026-58123](./hermes-webui/CVE-2026-58123.md) | hermes-webui | Critical | Unauthenticated shell access via the terminal API |
| [CVE-2026-61397](./cloudstack/CVE-2026-61397.md) | cloudstack | Critical (Apache rating) | Google login shares one token between requests, so an attacker reads the e-mail address of another user and passes the login check |
| [CVE-2026-68745](./cloudstack/CVE-2026-68745.md) | cloudstack | Important (Apache rating) | SAML2 signature check skipped when the IdP has no certificate |
| [CVE-2026-149782](./apscheduler/CVE-2026-149782.md) | apscheduler | High | Pickled jobs run code in the scheduler if an attacker can write to the job store, no fixed release yet |
| [CVE-2026-161556](./multica/CVE-2026-161556.md) | multica | Critical | HTML preview in Multica Desktop reads local files and steals the account token |
| [CVE-2026-161557](./multica/CVE-2026-161557.md) | multica | High | Issue rerun gives a run the identity of the issue creator, which opens their private agents |
| [CVE-2026-162573](./effect/CVE-2026-162573.md) | effect | High | HTTP client sends credentials to the redirect target on another site; no fix for `@effect/platform` yet |
| [CVE-2026-162888](./semaphore/CVE-2026-162888.md) | semaphore | Critical | LDAP over TLS accepts any certificate, so an attacker on the network can read passwords and forge logins |
| [CVE-2026-162889](./stremio-web/CVE-2026-162889.md) | stremio-web | Medium | A link replaces the streaming server without a question |
| [CVE-2026-162890](./eventyay/CVE-2026-162890.md) | eventyay | Medium | SSRF in the chat link preview; a second bug kept it out of reach in the affected commits |
| [CVE-2026-162903](./univer/CVE-2026-162903.md) | univer | Medium | Pasted `javascript:` links are stored in sheets |
| [CVE-2026-162904](./univer/CVE-2026-162904.md) | univer | Medium | Prototype pollution in `Tools.deepMerge()` |
| [CVE-2026-163907](./hyscribe/CVE-2026-163907.md) | hyscribe | High | Long slug lists in the REST API keep all CPU cores busy, unauthenticated denial of service |
| [CVE-2026-163997](./scrapy/CVE-2026-163997.md) | scrapy | High | A redirected robots.txt makes requests wait forever, so one website stops the whole crawl; no fixed release yet |
| More coming soon | | | ~13 CVEs currently in the assignment pipeline across the projects above |

---

## Published after the disclosure deadline

The vendors of these projects did not reply within 120 days. The findings have no CVE ID yet, and no fixed version exists as of 31 December 2026. Each writeup describes how to reduce the risk.

| Writeup | Project | Type | Summary |
|---------|---------|------|---------|
| [Milvus Filter Expression Injection in ZepIris](./zepiris/milvus-expression-injection.md) | zepiris | CWE-943 | Quotes in the tenant or face ID change the Milvus filter: search across all tenants, delete all face records |
| [Missing Authentication on the Face API of ZepIris](./zepiris/missing-authentication.md) | zepiris | CWE-306 | No login on the face API, so anyone who reaches it can replace the face of a registered person |
| [Hardcoded MinIO Credentials in the ZepIris Deployment](./zepiris/hardcoded-minio-credentials.md) | zepiris | CWE-798 | Fixed MinIO password and a public port give access to all stored face photos |
| [Code Execution Through Model Files in ZepIris](./zepiris/torch-load-deserialization.md) | zepiris | CWE-502 | A model file from the Hugging Face Hub runs code in the inference service |
| [Milvus Database of ZepIris Open to the Network Without a Login](./zepiris/unauthenticated-milvus-port.md) | zepiris | CWE-306 | The Milvus database with all face vectors is open to the network without a login |
| [Unauthenticated Java Deserialization in the CatBoost Training Driver](./catboost/trainingdriver-deserialization.md) | catboost | CWE-502 | The Spark training driver deserializes Java objects from any network client |
| [Java Deserialization of Pool Files in CatBoost for Spark](./catboost/poolreader-deserialization.md) | catboost | CWE-502 | A changed pool folder makes the Spark driver deserialize an attacker's Java object |
| [SSH Host Key Not Checked by the Built-in Git Client of Semaphore UI](./semaphore/ssh-host-key-verification.md) | semaphore | CWE-322 | The `go_git` client accepts any SSH host key, so an attacker on the network can replace the repository |

---

## Get in touch

If you maintain or contribute to an open source project and want it audited, just reach out. It costs nothing and the worst case is you get a clean bill of health.

**Email:** [katriel.moses@gmail.com](mailto:katriel.moses@gmail.com)  
**LinkedIn:** [linkedin.com/in/katriel-moses](https://linkedin.com/in/katriel-moses)

I'll always respond. If the project is open source, I'll take it on.

---

*All research is conducted on isolated local environments. No production systems are ever accessed. All disclosures follow a responsible disclosure process: reported privately to maintainers first, published only after CVEs are assigned, or after a 120-day disclosure deadline passed without a fix. Writeups for unfixed issues are marked.*
