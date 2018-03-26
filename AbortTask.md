Command to abort a specific Task
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice
> 2. p2 : "[taskname]" 		name of the specific task

```
LET vCurTask = '$(v.ph.taskname)';
call qccl.qmsapi.AbortTask('$(vService)', vCurTask);
if qccl.qmsapi.AbortTask.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.AbortTask.Result.Error
	// qccl.qmsapi.AbortTask.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```