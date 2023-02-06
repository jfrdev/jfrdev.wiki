

sinfo -a 
qTRDBF         up 5-08:00:00      2  alloc arctrdcn[019-020]
qTRDGPUBF      up 5-08:00:00      1   idle arctrdagn020

**qTRDBF**<br>
scontrol show partition qTRDBF

PartitionName=qTRDBF
   AllowGroups=ALL AllowAccounts=brainforge AllowQos=ALL<br>
   AllocNodes=ALL Default=NO QoS=N/A<br>
   DefaultTime=1-00:00:00 DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO<br>
   MaxNodes=UNLIMITED MaxTime=5-08:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIMITED<br>
   Nodes=arctrdcn[019-020]<br>
   PriorityJobFactor=1 PriorityTier=10 RootOnly=NO ReqResv=NO OverSubscribe=NO<br>
   OverTimeLimit=NONE PreemptMode=SUSPEND<br>
   State=UP TotalCPUs=64 TotalNodes=2 SelectTypeParameters=NONE<br>
   JobDefaults=(null)<br>
   DefMemPerNode=UNLIMITED MaxMemPerCPU=22800<br>

**qTRDGPUBF**<br>
scontrol show partition qTRDGPUBF<br>

PartitionName=qTRDGPUBF<br>
   AllowGroups=ALL AllowAccounts=brainforge AllowQos=ALL<br>
   AllocNodes=ALL Default=NO QoS=N/A<br>
   DefaultTime=1-00:00:00 DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO<br>
   MaxNodes=UNLIMITED MaxTime=5-08:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIMITED<br>
   Nodes=arctrdagn020<br>
   PriorityJobFactor=1 PriorityTier=10 RootOnly=NO ReqResv=NO OverSubscribe=NO<br>
   OverTimeLimit=NONE PreemptMode=SUSPEND<br>
   State=UP TotalCPUs=64 TotalNodes=1 SelectTypeParameters=NONE<br>
   JobDefaults=(null)<br>
   DefMemPerNode=UNLIMITED MaxMemPerCPU=15200<br>



