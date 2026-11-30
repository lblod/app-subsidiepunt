# Changelog
## Unreleased
## Deploy notes
```
```

## 2.34.0 (2026-11-30)
- [DGS-663] LEKP 1.0 - New step: Opvolgmoment 2027- #149⁠
- [DGS-724] LEKP 1.0 - Opvolgmoment 2027 - Activate step on 1 December
## Deploy notes
```
drc up -d
drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource
```
## 2.33.0 (2026-10-15)
- [DGS-720] Update aanpak-ketenoverlast deadline to midnight
## Deploy notes
```
drc restart migrations cache resource 
```
## 2.31.0 (2026-09-21)
- [DL-6569] Replace mu-auth by sparql-parser
- [DGS-657] ACMIDM service: use new strategy service image (aatauil/acmidm-login-service:0.1.0-verenigingen)
- [DGS-659] Bump mu-cl-resources
- [DGS-649] Implement deadline-extensions feature
- [DGS-664] Fix e-inclusies wrong verzend status being shown (actief instead of ingediend)
- [DGS-660] New Subsidy: Roma Experten Netwerk
## Deploy notes
```
drc up -d 
drc restart migrations cache resource database subsidy-applications-management subsidy-application-flow-management
```
#### Production only
In `docker-compose.override.yml`, ensure:
```
  resource:
    environment:
      LISP_DYNAMIC_SPACE_SIZE: "8192" # 1GB by default, increase to 8GB on systems with a lot of data
  database:
    environment:
      LISP_DYNAMIC_SPACE_SIZE: 8192
```
The `LISP_DYNAMIC_SPACE_SIZE` should be increased to 8192 in both services.

#### All environments
```
drc up -d database resource
```
## 2.31.0 (2026-08-07)
- [DGS-438] Support submitted_at and submitted_by for steps
- [DGS-661] frontend: fix status icon after submitting
## Deploy notes
```
drc up -d
drc restart resource cache
```
## 2.30.2 (2026-08-04)
- [DGS-644] Ketenoverlast subsidy: update startdate 17 august
## Deploy notes
```
drc restart migrations cache resource
```
## 2.30.1 (2026-08-03)
- [DGS-644] Ketenoverlast subsidy: update startdate
## Deploy notes
```
drc restart migrations cache resource
```
## 2.30.0 (2026-08-01)
- [DGS-644] New subsidy: Ketenoverlast aanpak
## Deploy notes
```
drc up -d
drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource
```
## 2.29.1 (2026-07-24)
- [DGS-654] Rollback bump of `lblod/acmidm-login-service` The bumped version doesn't support login of EA yet.
## Deploy notes
```
drc up -d login
```
## 2.29.0 (2026-07-01)
- [DGS-641] New subsidy: Ruimte voor vrouwen & meisjes
## Deploy notes
```
drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource
```
## 2.28.1 (2026-06-12)
- [DGS-643] Bump frontend: fix sticky filter issue
## Deploy notes
```
drc up -d
```
## 2.28.0 (2026-06-09)
- [DGS-642] content tweaks: pride-evenementen 2027-2029
- [DGS-638] deadline change: e-inclusies
## Deploy notes
```
drc restart migrations
drc restart cache resource subsidy-applications-management
```
## 2.27.0 (2026-05-30)
- [DL-7346] Bump acm-login service
- [DGS-636] New Pride-evenementen reeks (2027-2029)
- [DGS-639] Assenede: re-open LEKP 1.0 - Opvolgmoment 2026
## Deploy notes
```
drc up -d login login-dashboard login-subsidiedatabank
drc restart migrations cache resource subsidy-applications-management
```

## 2.26.0 (2026-05-06)
- Add fietssubsidy step 4 and set active 
- Update deadline step + subsidy nooddorpen to 30 september 2027
### Deploy notes
!important -> only deploy AFTER 30 april 23h59!
```
drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource
```

## 2.25.3 (2026-04-28)
- [DGS-630] acm/idm for subsidie dashboard [qa/prod], cleanup compose files

### Deploy notes
```
drc up -d frontend-dashboard login-dashboard frontend login-subsidiedatabank 
drc restart database cache identifier
```

cleanup dangling dashboard container

Configure the environment variables for the QA/PROD ACM/IDM environments

## 2.25.0 (2026-04-15)
- Frontend [v1.18.0](https://github.com/lblod/frontend-subsidiepunt/blob/0694d1f2a652f2173ec557882096854210783c67/CHANGELOG.md#v1180-2026-04-08)

### Deploy notes
```
drc up -d frontend
```
## 2.24.2 (2026-04-08)
- Hotfix after issue with: https://github.com/lblod/app-subsidiepunt/pull/128/changes with order of migrations.
### Deploy notes
```
drc up restart migrations
```

## 2.24.1 (2026-04-08)
- Hotfix after issue with: https://github.com/lblod/app-subsidiepunt/pull/128/changes with order of migrations.

### Deploy notes
#### On prod only
Ensure files:

```
./config/migrations/2026/20260406145610-fix-duplicate-verenigingen/20260408145504-restore-missing-data.graph
./config/migrations/2026/20260406145610-fix-duplicate-verenigingen/20260408145504-restore-missing-data.ttl
```
are added in the local migrations.

#### All environments
```
drc up restart migrations resource cache
```
## 2.24.0 (2026-04-08)
- [DGS-613]: add organizations support in the dashboard
- [DGS-629]: fix duplicate verenigingen issue

### Deploy notes
```
# MAKE A BACKUP!
drc restart migrations cache resource dispatcher
drc up -d dashboard
```

## 2.23.5 (2026-02-16)
- Hotfix frontend: https://github.com/lblod/frontend-subsidiepunt/pull/47
  - SeeAlso: DGS-624, DGS-625
### Deploy notes
#### Before deploying on PROD
```
git checkout config/subsidy-application-management/forms/sociale-cohesieplan/aanvraag/versions/20251111140827-init/form.json
git checkout docker-compose.yml
```
#### All environments
```
drc restart subsidy-applications-management
drc up -d frontend
```

## 2.23.4 (2026-02-12)
- Hotfix frontend: https://github.com/lblod/frontend-subsidiepunt/pull/46
  - SeeAlso: DGS-624
### Deploy notes
```
drc up -d frontend
```

## 2.23.3 (2026-02-03)
- Remove chars limit on fields for sociale cohesieplan subsidy
### Deploy notes
`drc restart subsidy-applications-management subsidy-application-flow-management cache resource`

## 2.23.2 (2026-01-23)
- Update Sociale Cohesieplan info link within form
### Deploy notes
`drc restart subsidy-applications-management subsidy-application-flow-management cache resource`
## 2.23.1 (2026-01-20)
- Update Sociale Cohesieplan info link
### Deploy notes
 ```drc restart migrations cache resource```
## 2.23.0 (2026-01-15)
- Automatically add subsidiestream to filter
- Filter option Subsidiepunt
- FIX: Provincie Antwerpen faulty step
- FIX: fietsinfrastructuur multiple values for single cell
### Deploy notes
```
drc restart migrations form-data-management db-cleanup subsidy-applications-management subsidy-application-flow-management cache resource
drc up -d frontend
```
## 2.22.0 (2025-12-22)
- Bump frontend subsidiepunt to `v1.16.1`
- Bump frontend subsidiedatabank to `v1.1.0`
- Added migration to flag dangling `ApplicationForm`. So we can easily track them if new ones appear.
- New subsidy: Sociale cohesieplan
- Update PR template
### Deploy notes
```
drc restart migrations
drc up -d frontend frontend-subsidiedatabank 
drc restart subsidy-applications-management subsidy-application-flow-management cache resource 
```
## 2.21.0 (2025-12-05)
- add new step lekp 1.0 - opvolgmoment 2026
### Deploy notes
`drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource`
## 2.20.0 (2025-11-14)
- Extend pride deadline to 14 november
### Deploy notes
```
drc restart migrations
drc restart cache resource
```
## 2.18.6 (2025-11-03)
- Enable detail view for ALL subsidies
- Update subsidies filter in subsidiedatabank
### Deploy notes
```
drc up -d
drc restart migrations
drc restart form-data-management
```
## 2.18.6 (2025-10-31)
- remove and fix fietsinfrastructuur identifiers (dossiernummers)
### Deploy notes
```
drc restart migrations
drc exec db-cleanup curl http://localhost/runCronjob?cronJobID=839f9343-d459-4793-bdae-36947d8f8573
drc restart resource cache
```
## 2.18.5 (2025-10-28)
- Postfix fietsinfrastructuur. 
  - Some improvements and corrections on the previous release hotfix. see also: [https://binnenland.atlassian.net/browse/DGS-592]
### Deploy notes
:warning: backup first
Also there is a local migration file to run!
#### Non Prod Environment
```
drc stop
cp -r ./data/db yyy-mm-dd-backup-db
drc up -d
drc exec db-cleanup curl http://localhost/runCronjob?cronJobID=839f9343-d459-4793-bdae-36947d8f8573
drc restart resource cache
```
#### Prod Environment
```
cd /data/app-borgmatic
docker compose exec borgmatic borgmatic create --stats --repository app-subsidiepunt
cd /data/app-subsidiepunt
drc restart migrations; # wait until success
drc exec db-cleanup curl http://localhost/runCronjob?cronJobID=839f9343-d459-4793-bdae-36947d8f8573
drc restart resource cache;
```
## 2.18.4 (2025-10-24)
- Fix the issue where fietsinfrastructuur subsidies were spread over pre and post fusie besturen. [https://binnenland.atlassian.net/browse/DGS-592]
  - In this solution, we remove the subsidies that were spread, from the pre-fusion besturen
  - The only change for the users; is that in the these move subsidies will be registed as 'createdBy' the post-fusion besturen.
- Bump frontend subsidiedatabank to `v1.0.1`
### Deploy notes
:warning: backup first
Also there is a local migration file to run!
#### Non Prod Environment
```
drc stop
cp -r ./data/db yyy-mm-dd-backup-db
drc up -d
drc exec db-cleanup curl http://localhost/runCronjob?cronJobID=839f9343-d459-4793-bdae-36947d8f8573
drc restart resource cache
```
#### Prod Environment
```
cd /data/app-borgmatic
docker compose exec borgmatic borgmatic create --stats --repository app-subsidiepunt
cd /data/app-subsidiepunt
drc restart migrations; # wait until success
drc exec db-cleanup curl http://localhost/runCronjob?cronJobID=839f9343-d459-4793-bdae-36947d8f8573
drc restart resource cache;
drc up -d frontend-subsidiedatabank
```
## 2.18.0 (2025-10-08)
- Reopen fietsinfrastructuur skipped steps for berlare
- Reopen e-inclusie subsidie of wielsbeke
- Reopen e-inclusie subsidy of Borsbeek
### Deploy instructions
`drc restart migrations cache resource`
# 2.17.1
- Add missing dct:source to 2 fietsinfrastructuur steps in brugge account
### Deploy instructions
`drc restart migrations cache resource`
# 2.17.0
- New subsidy train-the-trainer
### Deploy instructions
`drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource`
## 2.16.2 (2025-09-12)
- Fix LEKP 1.0 deadline for last instead of first step changed
### Deploy instructions
`drc restart migrations cache resource`
## 2.16.1 (2025-09-12)
- Fix fietsinfrastructuur bug for 4 orgs
### Deploy instructions
`drc restart migrations cache resource`
## 2.16.0 (2025-09-11)
- add new pride evenementen subsidy
- subsidy-applications-management: fix form found in multiple graphs issue (subsidiedatabank graph)
### Deploy instructions
`drc up -d`
`drc restart migrations subsidy-applications-management subsidy-application-flow-management cache resource`
## 2.15.0 (2025-09-04)
- extend deadline for e-inclusie
- Fix faulty status for LEKP 1.0 old submissions
- extend deadline LEKP 1.0 - last step
### Deploy instructions
`drc up -d`
`drc restart migrations dispatcher subsidy-applications-management cache resource`


## 2.14.2 (2025-08-12)
- stadsvernieuwing projectsubsidie fase 2
   - fix text
   - add missing subsidieprcedure step type triple
### Deploy instructions
`drc restart migrations subsidy-applications-management cache resource`

## 2.14.0 (2025-08-08)
- add new step stadsvernieuwing - projectsubsidie - 2025
- `drc restart migrations; drc restart cache resource subsidy-application-flow-management subsidy-applications-management`
  
### Deploy instructions
## 2.13.0 (2025-08-08)
- cleanup dispatcher rules (restrict)
- introduce subsidiedatabank frontend
- Add subsidiedatabank graph populated by migrations & db-cleanup
- update subsidies producer config 
- Add concept-scheme for filter-form dropdowns
- update frontend images to use static-file
- add reverse-host for correct frontend routing

### Deploy instructions
`git pull`
task: frontend-subsidiedatabank override:
```
  frontend-subsidiedatabank:
    environment:
      VIRTUAL_HOST: "subsidiedatabank.abb.vlaanderen.be"
      LETSENCRYPT_HOST: "subsidiedatabank.abb.vlaanderen.be"
      LETSENCRYPT_EMAIL: "support+servers@redpencil.io"
      STATIC_FOLDERS_REGEX: "^/(assets|font|files|@appuniversum)/"
      EMBER_ACMIDM_CLIENT_ID: "49df4086-d456-4bac-8162-1e89c983e5a1"
      EMBER_ACMIDM_SCOPE: "openid vo rrn profile abb_subsidiedatabank"
      EMBER_ACMIDM_AUTH_URL: "https://authenticatie-ti.vlaanderen.be/op/v1/auth"
      EMBER_ACMIDM_LOGOUT_URL: "https://authenticatie-ti.vlaanderen.be/op/v1/logout"
      EMBER_ACMIDM_AUTH_REDIRECT_URL: "https://subsidiedatabank.abb.vlaanderen.be/authorization/callback"
      EMBER_ACMIDM_SWITCH_REDIRECT_URL: "https://subsidiedatabank.abb.vlaanderen.be/switch-login" 
``` 
`drc up -d`
`drc restart dispatcher migrations delta-producer-publication-graph-maintainer-subsidies`
!important: migrations might take longer then usual
`drc restart database cache resource form-data-management subsidy-application-flow-management subsidy-applications-management`


## 2.11.0 (2025-06-24)
### Backend
 - Added basic ldes producer for LDES-based data exchange with Kalliope see also: DGS-475
 - fix op consumer config to avoid accidental deletes
 - reset OP-consumer

## v1.3.0 (2024-09-05)
- fix the required bicycle infrastructure file uploads
- update e-inclusion verantwoording form
- add db-cleanup
- update frontend
## v1.2.0 (2024-08-13)
### login
- add organization environment variables
## v1.2.0 (2024-08-14)
### General
- Add verenigingen support in subsidiepunt
## v1.1.3 (2025-05-21)
### Frontend
- v1.1.3
## v1.1.2 (2025-05-21)
### Frontend
- v1.1.2
## v1.1.1 (2024-07-03) HOTFIX
- Add missing rdf types to exisiting form-data
## v1.1.0 (2024-07-03)
### General
#### Migrations
- append-loket-admin-rights-to-abb
#### Delta-producer
- Change graph match to subsidieGebruiker
## v1.0.0 (2024-06-25)
### General
- Initial state loket data import
