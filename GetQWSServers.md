Command to get all available QWS instances for this cluster.
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice

```
call qccl.qmsapi.GetQWSServers('$(vService)');
if qccl.qmsapi.GetQWSServers.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.GetQWSServers.Result.Error
	// qccl.qmsapi.GetQWSServers.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```