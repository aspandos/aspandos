I'm Aspandiyar Kurman. I build AI automations and integrations with n8n, the Claude API, Python and Camunda 8, and I live in the Czech Republic.

AI coding agents write the code under my direction. I pick what to build, design the system and test the result.

### Fixes merged in Camunda's connectors

- [#10540](https://github.com/camunda/connectors/pull/10540): the AI Agent connector failed a model call when a tool-call argument was a JSON null (OpenAI provider). I found it in my own Camunda demo and reported it as [#10533](https://github.com/camunda/connectors/issues/10533). The fix is included in Camunda's connectors 8.10.7.
- [#10824](https://github.com/camunda/connectors/pull/10824): fixes with tests in the ServiceNow, UiPath and Blue Prism connector templates. A ServiceNow query is sent as typed and no longer loses its spaces. Empty UiPath and Blue Prism fields that a hidden expression reads are no longer replaced by a process variable of the same name. The UiPath OAuth token endpoint is built from the instance URL, where it used to point at one fixed cloud host.

### Reports Camunda fixed

- rpa-worker [#265](https://github.com/camunda/rpa-worker/issues/265): on the 1.3.3 Windows build, Zeebe jobs failed before the robot started. I reported it with an analysis of the cause, and Camunda fixed it in [#266](https://github.com/camunda/rpa-worker/pull/266). Before the merge, the fix's Windows build was retested on my PC and completed all 8 test jobs.

### Open reports

- connectors [#10633](https://github.com/camunda/connectors/issues/10633): an outbound connector job is never failed when its result holds an integer outside the 64-bit range, so the request repeats after every job timeout. Proposed fix: [#10735](https://github.com/camunda/connectors/pull/10735).
- connectors [#10788](https://github.com/camunda/connectors/issues/10788): the MCP client reports a failed tool call as successful. Proposed fix: [#10789](https://github.com/camunda/connectors/pull/10789).
- rpa-worker [#261](https://github.com/camunda/rpa-worker/issues/261): robot output variables are set on the process instance, so output mappings and multi-instance output collection miss them.

### Case studies

- [Invoice IDP & RPA](https://aspandos.com/work/camunda-invoice/): a Camunda 8 demo on my PC, on made-up invoices. A local model reads each invoice, a DMN table decides which ones need a person, and a Robot Framework robot types the approved ones into a mock ERP.
- [Lead Intake](https://aspandos.com/work/lead-intake/): a live web form. Write to a made-up company as a customer, and n8n and Claude sort your message within seconds. The code is public: [n8n-lead-intake](https://github.com/aspandos/n8n-lead-intake).
- [Insurance Assistant](https://aspandos.com/work/insurer-assistant/): a Claude chat guide to a Czech health insurer's public pages. Code checks every quote, number and link.
- [CRM Campaign](https://aspandos.com/work/crm-campaign/): a demo bank campaign on simulated data. SQL chooses the clients, Mautic sends the messages, and a report measures the result against a group that got nothing.

More work and my CV are on [aspandos.com](https://aspandos.com). The site's source is private because it uses licensed components; its built pages are in [aspandos.github.io](https://github.com/aspandos/aspandos.github.io).

[Contact](https://aspandos.com/contact/)
