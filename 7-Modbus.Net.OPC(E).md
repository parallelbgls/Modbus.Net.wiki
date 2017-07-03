![class OPC](https://github.com/parallelbgls/Modbus.Net/blob/dev/pic/PNG/ENG/Class%20OPC.png)

### Basic Concept

OPC is a real time communication protocol by OPC Foundation, based on two ways, OPC DA based on DCOM, and OPC UA based on TCP.

### Address

One thing should be marked here:
* Your OPC point table should follow one of the below specifications.
  1. Only one folder, included all point messages.
  2. Tree folding, every tag should include all parent name with split tags between each folder.

Otherwise do not using Modbus.Net.OPC but H-opc directly.

Modbus.Net.OPC has a speial Formater called AddressFormaterOPC.

There is a Lambda Function in paramter, the param of this lambda function is machine and address, please create OPC Tag by using these two instances.

e.g.

If your tag is "1/15/Value_Opening", 1 is Id, 15 is station no, and Value_Opening is the name of address.<br>
Split Tag is "/".<br> 
Following rule 2nd. Lambda expression should like this:

```C#
(baseMachine, addressUnit) => return new string[]{baseMachine.Id, ((XXUnitExtend)addressUnit.unitExtend).stationId, addressUnit.Name};
```

Following rule 1st. Lambda expression should like this:<br>
(Split Tag append value to '')

```C#
(baseMachine, addressUnit) => return new string[]{baseMachine.Id+"."+((XXUnitExtend)addressUnit.unitExtend).stationId+"."+addressUnit.Name};
```

If your tag is "1.15.Value_Opending", following rule 2nd, then change split tag to '.'.

### Regular Expression.

All tags will match to OPC Server tag defaultly using regular expression, so each tag will be compare following all regular expression rules.

e.g. If you want to use wild card for the first tag

```C#
(baseMachine, addressUnit) => return new string[]{"(.*)", baseMachine.Id, ((XXUnitExtend)addressUnit.unitExtend).stationId, addressUnit.Name};
```

### Permission

You should run your application as Administrator if your OPC Server is hosted on Administrator, otherwise code will throw error when creating a connection.

### Caution（from 1.3.9）

All tags should not use tab('\r'), Modbus.Net.OPC use it to split tags.<br>
A fake area and address is required in AddressUnit, because "GetDatas" and "SetDatas" use it as a parameter. Modbus.Net require unique address in device even though OPC doesn't use it. 

### How to write OPC Link address.

OPC DA should like "opcda://{PC-Name}/{OPC-Software-Name}".<br>
For DA using Matrikon OPC Client to check address.

OPC UA should like "opc.tcp://{PC-Name}/{Opc-Software-Name}"。