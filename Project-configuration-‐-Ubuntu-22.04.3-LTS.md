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