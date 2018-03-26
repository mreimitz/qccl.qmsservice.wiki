Command to count all currently running tasks on a specific qds node of this cluster
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice
> 2. p2 : "[category]" 		QDS category

```
LET vCurCategory = '$(v.ph.category)';
call qccl.qmsapi.GetRunningTasksByCategory('$(vService)', vCurCategory);
if qccl.qmsapi.GetRunningTasksByCategory.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.GetRunningTasksByCategory.Result.Error
	// qccl.qmsapi.GetRunningTasksByCategory.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```