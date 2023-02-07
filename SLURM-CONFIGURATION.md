

sinfo -a 
qTRDBF         up 5-08:00:00      2  alloc arctrdcn[019-020]
qTRDGPUBF      up 5-08:00:00      1   idle arctrdagn020

**PARTITIONS**<br><br>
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

***

**NODES**<br><br>
**arctrdcn019**

scontrol show node arctrdcn019<br>
NodeName=arctrdcn019 Arch=x86_64 CoresPerSocket=16 <br>
   CPUAlloc=32 CPUTot=32 CPULoad=4.00<br>
   AvailableFeatures=(null)<br>
   ActiveFeatures=(null)<br>
   Gres=(null)<br>
   NodeAddr=arctrdcn019 NodeHostName=arctrdcn019 Version=21.08.8-2<br>
   OS=Linux 5.4.0-135-generic #152-Ubuntu SMP Wed Nov 23 20:19:22 UTC 2022 <br>
   RealMemory=772430 AllocMem=96000 FreeMem=755299 Sockets=2 Boards=1<br>
   MemSpecLimit=8192<br>
   State=ALLOCATED ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A<br>
   Partitions=qTRDBF <br>
   BootTime=2022-12-08T22:55:54 SlurmdStartTime=2022-12-08T22:58:14<br>
   LastBusyTime=2023-02-07T08:12:41<br>
   CfgTRES=cpu=32,mem=772430M,billing=32<br>
   AllocTRES=cpu=32,mem=96000M<br>
   CapWatts=n/a<br>
   CurrentWatts=0 AveWatts=0<br>
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


**arctrdcn020**

scontrol show node arctrdcn020
NodeName=arctrdcn020 Arch=x86_64 CoresPerSocket=16 <br>
   CPUAlloc=32 CPUTot=32 CPULoad=4.00<br>
   AvailableFeatures=(null)<br>
   ActiveFeatures=(null)<br>
   Gres=(null)<br>
   NodeAddr=arctrdcn020 NodeHostName=arctrdcn020 Version=21.08.8-2<br>
   OS=Linux 5.4.0-135-generic #152-Ubuntu SMP Wed Nov 23 20:19:22 UTC 2022><br>
   RealMemory=772430 AllocMem=96000 FreeMem=755458 Sockets=2 Boards=1<br>
   MemSpecLimit=8192<br>
   State=ALLOCATED ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A<br>
   Partitions=qTRDBF <br>
   BootTime=2022-12-08T23:25:26 SlurmdStartTime=2022-12-08T23:27:46<br>
   LastBusyTime=2023-02-07T06:24:19<br>
   CfgTRES=cpu=32,mem=772430M,billing=32<br>
   AllocTRES=cpu=32,mem=96000M<br>
   CapWatts=n/a<br>
   CurrentWatts=0 AveWatts=0<br>
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s<br>











