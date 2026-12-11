# Test Healthcare

Frappe app that holds customisations promoted by Custom Migrator
(`fixtures/` and `<module>/custom/`). Install it on the source and receiving
sites, set it as the **Target App** in Migrator Settings, and merge the
promotion pull requests into this repository.

## Install

```bash
bench get-app https://github.com/<owner>/<repo> --branch Develop
bench --site <site-name> install-app test_healthcare
```
