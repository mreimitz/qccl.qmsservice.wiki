Command to get all available categories for this cluster.
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice

```
call qccl.qmsapi.GetCategories('$(vService)');
if qccl.qmsapi.GetCategories.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.GetCategories.Result.Error
	// qccl.qmsapi.GetCategories.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```