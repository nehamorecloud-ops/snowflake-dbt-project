# Snowflake + dbt Project — Progress Log

## Repo
https://github.com/nehamorecloud-ops/snowflake-dbt-project

## Environment
- OS: Windows
- Python venv: C:\Users\neham\snowflake_dbt_project\venv
- dbt-core: 1.12.2
- dbt-snowflake: 1.12.0

## Snowflake setup (done via SnowSQL, since Snowsight UI had a stuck CoCo popup)
- Account identifier: npkaucp-of21814
- User: NEXUSNEHA
- Warehouse: dbt_wh (XSMALL, auto-suspend 60s)
- Database: dbt_db
- Role: dbt_role (granted to NEXUSNEHA, set as default role + warehouse)

## dbt project
- Project name: my_dbt_project
- Location: C:\Users\neham\snowflake_dbt_project\my_dbt_project
- Target schema: dbt_dev
- profiles.yml: C:\Users\neham\.dbt\profiles.yml (NOT committed to git — correct)
- `dbt debug` passed, connection confirmed working

## Git / GitHub
- Local repo initialized, .gitignore in place (target/, dbt_packages/, logs/, venv/, etc.)
- Pushed to GitHub: nehamorecloud-ops/snowflake-dbt-project
- Branch: main
- Note: had a GitHub auth mix-up (credential manager cached wrong account
  `sparknehapatil` instead of `nehamorecloud-ops`) — resolved via browser auth prompt

## Status: ✅ Fully set up and connected. Only the default example models exist so far.

## Next steps (not yet done)
1. Run `dbt run` to build the example models in Snowflake and verify output in dbt_db.dbt_dev
2. Load real/sample source data into Snowflake (raw schema)
3. Build first real staging model (e.g. stg_customers) with a sources.yml
4. Add basic tests (unique, not_null)
5. Decide on CI/CD approach (GitHub Actions) — not yet discussed in depth 
