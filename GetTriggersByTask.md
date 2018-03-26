Command to get all triggers by taskname
> Parameter
> 1. p1 : "[server]:[port]"	servername and port of the current qccl.qmsservice
> 2. p2 : "[taskname]" 		name of the specific task

```
LET vCurTask = '$(v.ph.taskname)';
call qccl.qmsapi.GetTriggersByTask('$(vService)', vCurTask);
if qccl.qmsapi.GetTriggersByTask.Result.Error = 1 then
	// #CMT# Handle Error Message
	// qccl.qmsapi.GetTriggersByTask.Result.Error
	// qccl.qmsapi.GetTriggersByTask.Result.Error.Message
else
	// #CMT# Work with Result
end if;
```