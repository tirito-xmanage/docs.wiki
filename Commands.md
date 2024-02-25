## help
Shows help message

## server
> Category with all server-related subcommand
>
> Usage: server [subcommand]

### create
> Creates server on the current machine
>
> Arguments: none

### delete
> Deletes existing server(s) on the current machine 
>
> Arguments: [Server ID/name OR all] 

### start
> Starts server
>
> Arguments: [Server ID/name OR all] 

### restart
> Restarts server
>
> Arguments: [Server ID/name OR all] 

### stop
> Stops server
>
> Arguments: [Server ID/name OR all] 

### status 
> Shows current server's status with the server's output
>
> Arguments: [Server ID/name]

### show/info
> Shows current server's information. It doesn't show it's state and resources usage!
>
> Arguments: [Server ID/name]

### logs
> Shows ALL server's logs. Be careful with it!
>
> Arguments: [Server ID/name]

### list
> Shows servers list with their current information
>
> Arguments: none

### edit
> Edits server's resources limit and information
> 
> Arguments: [Server ID/name] [type]
>
> Types: name, cpulimit, ramlimit, swaplimit, disklimit, ioweight, ports, startup

### edit-systemd
> Opens server's configuration file and saves it
> 
> Arguments: [Server ID/name]

### monitor 
> Shows real-time server status. Might be buggy!
>
> Arguments: [Server ID/name]

### move-file
> Moves file(s) to the server's directory. Directories are supported too
>
> Arguments: [Server ID/name] [file] [file] ...

### copy-file
> Copies file(s) to the server's directory. Directories are supported too
>
> Arguments: [Server ID/name] [file] [file] ...

### delete-file
> Deletes file(s) from the server's directory. Directories are supported too
>
> Arguments: [Server ID/name] [file] [file] ...

### files
> Shows server's files
>
> Arguments: [Server ID/name]

### create-backup
> Creates backup from the server's files
>
> Arguments: [Server ID/name]

### delete-backup
> Deletes existing backup
>
> Arguments: [Server ID/name]

### backups
> Shows server's backups
>
> Arguments: [Server ID/name]