Command to get all available RMS instances for this cluster.
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice

```
call qccl.qmsapi.GetRMSServers('$(vService)');
if qccl.qmsapi.GetRMSServers.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.GetRMSServers.Result.Error
	// qccl.qmsapi.GetRMSServers.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```