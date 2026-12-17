# v2026.1

## Highlights

- Feature: The `/verify` endpoint now supports all the credential types supported by the verifier portal, including PDFs signed with eIDAS 1
- Feature: Support for Digital Product Passport (DPP) credentials based on UNTP 0.7.0
- Webhook endpoints reimplemented as part of the API (Django Ninja)
- Fixed the signing of workbench snapshots
- Improved reliability through extended unit tests and related bugfixes

## More details

Merged PRs

<details>

- Move webhook endpoints to API and fix snapshot issuance ([#46](https://farga.pangea.org/ereuse/idhub/pulls/46))
- Extend unit tests and do some related bugfixes ([#44](https://farga.pangea.org/ereuse/idhub/pulls/44))
- dpp/untp_0_7_0 ([#42](https://farga.pangea.org/ereuse/idhub/pulls/42))

</details>

Full Changelog: https://github.com/eReuse/IdHub/commits/v2026.1

# v2025.1

2025-07-31

## Highlights

- Feature: Ability to add custom credential schema and context provided by file or URL
- Feature: Ability to add custom document templates (template in HTML, result in PDF)
- Feature: Added database backup support
- Improved reliability of automated demo deployments
- Improved the verifiable credential of an evidence signed by workbench

## More details

Merged PRs

<details>

- 2025-12-09 Updated pyvckit's function names ([#37](https://farga.pangea.org/ereuse/IdHub/pulls/37))
- 2025-11-16 bugfix demo problem when running on cronjob ([#34](https://farga.pangea.org/ereuse/IdHub/pulls/34))
- 2025-11-14 dbbackup ([#33](https://farga.pangea.org/ereuse/IdHub/pulls/33))
- 2025-11-11 didweb_custom ([#28](https://farga.pangea.org/ereuse/IdHub/pulls/28))
- 2025-10-13 Mejoras visualizacion pdf html de credenciales ([#27](https://farga.pangea.org/ereuse/IdHub/pulls/27))
- 2025-10-07 improve_pdf ([#26](https://farga.pangea.org/ereuse/IdHub/pulls/26))
- 2025-07-31 dpp v3 ([#13](https://farga.pangea.org/ereuse/IdHub/pulls/13))
- 2025-07-28 dynamic templates of PDF and schemas ([#21](https://farga.pangea.org/ereuse/IdHub/pulls/21))
- 2025-07-09 docker-improvements__dppv3_dynamic-templates ([#24](https://farga.pangea.org/ereuse/IdHub/pulls/24))
- 2025-06-10 docker: some deployment fixes ([#22](https://farga.pangea.org/ereuse/IdHub/pulls/22))
- 2025-06-08 issue_236__rproxy ([#16](https://farga.pangea.org/ereuse/IdHub/pulls/16))
- 2025-06-06 proper handling of next link when login ([#18](https://farga.pangea.org/ereuse/IdHub/pulls/18))
- 2025-06-05 add init admin user and org when not in demo ([#19](https://farga.pangea.org/ereuse/IdHub/pulls/19))
- 2025-06-05 revelant-improvements-from-dpp-v3 ([#20](https://farga.pangea.org/ereuse/IdHub/pulls/20))
- 2025-01-30 label_token ([#8](https://farga.pangea.org/ereuse/IdHub/pulls/8))
- 2025-01-30 add key for open service ([#9](https://farga.pangea.org/ereuse/IdHub/pulls/9))
- 2025-01-29 add predefined_token in initial_datas ([#6](https://farga.pangea.org/ereuse/IdHub/pulls/6))
- 2025-01-29 idhub-docker ([#5](https://farga.pangea.org/ereuse/IdHub/pulls/5))
- 2025-01-07 cred_snapshots ([#4](https://farga.pangea.org/ereuse/IdHub/pulls/4))

</details>

Full Changelog: https://github.com/eReuse/IdHub/commits/v2025.1

# v2024.2

- 2024-06-14 webhook ([#2](https://farga.pangea.org/ereuse/IdHub/pulls/2))
- 2024-06-11 pyvckit ([#1](https://farga.pangea.org/ereuse/IdHub/pulls/1))
- 2024-04-02 pilot-ereuse ([#209](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/209))

Full Changelog: https://github.com/eReuse/IdHub/commits/v2024.2

# v2024.1

- 2024-03-18 bugfix/187-nan-date ([#193](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/193))
- 2024-03-18 fix ([#192](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/192))
- 2024-03-15 pdf_lafede ([#191](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/191))
- 2024-03-13 feature/129-add-delete-boton ([#186](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/186))
- 2024-03-08 Run E2E tests in the CI/CD pipeline ([#178](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/178))
- 2024-03-07 promotion_sendmail ([#172](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/172))
- 2024-03-07 refactor text and vars when sending email ([#171](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/171))
- 2024-03-01 remove-schemas ([#159](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/159))
- 2024-02-29 Highlight current page in custom tables ([#146](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/146))
- 2024-02-28 bugfix/136-messages-errors-validation ([#155](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/155))
- 2024-02-26 features/132-navegabilidad-credenciales ([#153](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/153))
- 2024-02-26 encrypt2 ([#149](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/149))
- 2024-02-22 encrypt2 ([#145](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/145))
- 2024-02-22 Added tests for the dashboard events filter ([#144](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/144))
- 2024-02-22 Filtered events for the user and admin dashboards ([#140](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/140))
- 2024-02-15 bugfix/136-upload-bad-credentials ([#138](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/138))
- 2024-02-14 feature-revoke ([#137](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/137))
- 2024-02-13 124-didweb-instead-didkey ([#135](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/135))
- 2024-01-31 Fix admin template table name and description ordering bug ([#107](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/107))
- 2024-01-31 Download DIDKit wheel and change incorrect image tag ([#103](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/103))
- 2024-01-31 Fixed job runner tag ([#102](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/102))
- 2023-12-14 add translation ([#90](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/90))
- 2023-11-27 Added pagination and column sorting to the admin dashboard table ([#80](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/80))
- 2023-11-17 Updated admin event dashboard to show verbose names for event types ([#77](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/77))
- 2023-11-15 Pushed ssi functionality to idhub repo ([#75](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/75))
- 2023-11-14 events ([#76](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/76))
- 2023-11-03 feature/templates ([#71](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/71))
- 2023-10-19 feature/reset-password ([#67](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/67))
- 2023-10-18 feature/profile ([#66](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/66))
- 2023-09-28 temporal push to share progress ([#53](https://farga.pangea.org/trustchain-oc1-orchestral/IdHub/pulls/53))

Full Changelog: https://github.com/eReuse/IdHub/commits/v2024.1
