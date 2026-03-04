# heroku-buildpack-duckdb

Heroku buildpack that installs the [DuckDB](https://duckdb.org/) native C library (`duckdb.h` + `libduckdb.so`) so that gems with native extensions — such as the [`duckdb` Ruby gem](https://github.com/suketa/ruby-duckdb) — can compile and run on Heroku.

## How It Works

During the **build phase** the buildpack:

1. Downloads the pre-built DuckDB C library (`libduckdb-linux-amd64.zip`) from the official GitHub releases.
2. Caches the archive to speed up subsequent builds.
3. Installs `duckdb.h` and `libduckdb.so` into `$BUILD_DIR/.heroku/duckdb/`.
4. Exports `LD_LIBRARY_PATH`, `LIBRARY_PATH`, `CPATH`, and `BUNDLE_BUILD__DUCKDB` so the Ruby buildpack can find the library during `bundle install`.

At **runtime** a `.profile.d` script ensures the shared library remains on the load path.

## Target Platform

**linux-amd64** — the architecture used by all current Heroku stacks (including `heroku-24`).

## Usage

Add this buildpack **before** the Ruby buildpack (index 1) so DuckDB is available when `bundle install` compiles native extensions:

```bash
heroku buildpacks:add -i 1 https://github.com/developer-mindpal/rails-duckdb-heroku-buildpack -a your-app

# Verify order (duckdb must appear before heroku/ruby):
heroku buildpacks -a your-app
```

Expected output:

```
=== your-app Buildpack URLs
1. https://github.com/developer-mindpal/rails-duckdb-heroku-buildpack
2. heroku/ruby
```

Then deploy as usual:

```bash
git push heroku main
```

## Configuration

### Custom DuckDB Version

By default the buildpack installs DuckDB **v1.4.3**. To use a different version:

```bash
heroku config:set DUCKDB_VERSION=1.4.3 -a your-app
```

The version must match a tag on the [DuckDB GitHub releases](https://github.com/duckdb/duckdb/releases) page (without the `v` prefix).

## Gemfile

Make sure your `Gemfile` includes the `duckdb` gem:

```ruby
gem 'duckdb', '~> 1.4'
```
