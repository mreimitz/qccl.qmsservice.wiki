Command to get all available server instances for this cluster.
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice

```
call qccl.qmsapi.GetAllServers('$(vService)');
if qccl.qmsapi.GetAllServers.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.GetAllServers.Result.Error
	// qccl.qmsapi.GetAllServers.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```