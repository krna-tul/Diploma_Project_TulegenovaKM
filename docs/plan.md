# Project Plan and Risks

Updated on 30 December 2026.

Developer: Karina Tulegenova (analysis, architecture, frontend and backend, testing, documentation). Supervisor: Yersultan Tulebayev (review of scope, architecture and the evaluation plan). AITU representatives confirm the business process, forms and IT access.

The diploma is an individual project. Tasks and their current stages are kept on the [YouTrack DIP board](https://karinatulegenova.youtrack.cloud/issues/DIP); the task list with due dates is in [youtrack.md](youtrack.md).

## Stages, September 2026 – May 2027

| Period | Planned result | State on 30 December 2026 |
| --- | --- | --- |
| September – October 2026 | Requirements, literature, comparisons, early prototype, first pre-defence on 24 October | Materials prepared |
| November 2026 | Agreed architecture, roles and data model | Done (DIP-12) |
| December 2026 – February 2027 | Backend, permissions, appointments, plans, meetings, visits, final forms and archive | In progress: a first working server version exists |
| March 2027 | Integration testing, academic office, import, localisation and audit | Planned; external integrations depend on IT |
| April 2027 | Pilot, comparison with the manual process and analysis of results | Planned; needs consenting users and a test environment |
| May 2027 | Fixes, diploma, guides and defence | Planned |

## Open dependencies

- The approved template of Appendix 4 (final checklist) has not been received from the School.
- Access for SSO, HR, e-mail and electronic signature has to be granted by IT.
- Deployment on a university server and backups have to be agreed.

## Risks

| Risk | Impact | Mitigation | Owner |
| --- | --- | --- | --- |
| No approved appendices | Wrong forms | Obtain the templates and check the fields | Karina / School |
| Users unavailable | No pilot results | Schedule participants early; do not replace them with assumptions | Karina |
| Observation leak | Loss of trust | Separate private notes from reports; object permissions | Karina |
| Scope too broad | Implementation delay | Modular monolith; integrations after the MVP | Karina |
| Unknown calendar | Wrong plan deadline | University calendar before production | School |
| Localisation and SSO not verified | Rollout errors | Agree contracts with IT | Karina / IT |
