## Building the application
In order build the application run it in the working directory of the project :
```angular2html
cargo build --verbose
```
Or for release-optimised version :
```angular2html
cargo build --release --verbose
```
## Running in the test enviroment
For further information consult [this article](https://github.com/legeof008/linux-fs-audit/wiki/Development-setup-%E2%80%90-Ubuntu-22.04.3-LTS).
The most important step is running the built executable with `superuser` privileges, in order to connect to a `Unix` socket, which is a default method of communication with `audit daemon` in real-time.

## Running the application with app-specific settings
In order to run the application, within the same directory as the program, `settings.json` has to be present.
Directory view:
```console
./
    -> ./settings.json (settings)
    -> ./linux-fs-audit (executable)
```
It's contents should be:
```json
{
  "log_level": "{ Debug/Info }",
  "dispatcher_directory":"{ path to dispatcher/unix socket }",
  "view_mode": "{ Mock/Http/Sqlite }",
  "view_mode": "Sqlite",
  "http_settings": {
    "http_destination": "localhost:8085"
  },
  "sqlite_settings": {
    "db_path": "{ path to .sqlite db}"
  }
}
```
* `log_level`: is the lowest priority level of log messages which will be printed out by the logger by default.
* `dispatcher_directory` is the directory of the unix socket, configured as output by auditd
* `view_mode` is the API output direction setting, which will be triggered by observing an action
* `http_destination` will be the destination to which in `Http` `view_mode`, information will be sent to
* `db_path` will be the destination on your file system of the `sqlite` db file, if it does not exist, program will create it for you with the correct schema.
