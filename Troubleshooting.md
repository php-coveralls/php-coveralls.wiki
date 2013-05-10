# Troubleshooting

## Composer install failed!

Try `--prefer-source` option.

```sh
composer install --dev --prefer-source
```

## Failed to submit json_file!

Try `--verbose (or -v)` to confirm server response status.

```sh
php vendor/bin/coveralls -v
```

- 500 error
    - restart build or job
- 400 error
    - configuration may be wrong

## Want to ignore interface files from coveralls stats

Use `--exclude-no-stmt` CLI option or add `exclude_no_stmt: true` in `.coveralls.yml`.

```sh
# use CLI option
php vendor/bin/coveralls --exclude-no-stmt
```

```yml
# or configure .coveralls.yml
exclude_no_stmt: true
```
