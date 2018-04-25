This documentation is still work in progress and its content is definitely subject to change. Please do not expect the application to behave the way described in this draft. 

# Commandline

## Arguments and flags

### -h, --help

Show the help information of the server command.

### -v, --version

Show current version information.

### --headless (,_-d_, _--daemon_)

Start the server in headless mode. The server is started without changing into shell mode. This is used to start a local server without direct user interaction. The _-d_ and _--daemon_ flags might be used to start the server as an OS dependent service in a later version.

### -i, --addr 

Defines the IP address the server should be bound to. Defaults to the loopback address if the flag is not present and to the wildcard address if just the flag with no address is provided.

#### Usage
`-i 10.10.10.10` 

# Shell

The shell is an interactive CLI while the server is running to issue commands to the server