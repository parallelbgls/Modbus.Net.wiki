```mermaid
classDiagram
    class SiemensMachine~TKey,TUnitKey~ {
        +AddressFormater: AddressFormaterSiemens
        +AddressCombiner: AddressCombinerContinus
        +SiemensMachine(id, alias, type, connectionString, model, addresses, ...)
    }
    class SiemensUtility {
        +Endian: Endian (BigEndianLsb)
        +GetDatasAsync(startAddress, count, originalCount)
        +SetDatasAsync(startAddress, contents, originalCount)
        -wrapper: SiemensProtocol
    }
    class SiemensProtocol {
        <<abstract>>
        +ConnectAsync() Task~bool~
    }
    class SiemensTcpProtocol {
        +CreateReference()
        +EstablishAssociation()
    }
    class SiemensPpiProtocol
    class SiemensController
    class SiemensTcpController
    class SiemensPpiController
    class SiemensMachineModel {
        <<enum>>
        S7_200
        S7_200_Smart
        S7_300
        S7_400
        S7_1200
        S7_1500
    }

    BaseMachine <|-- SiemensMachine
    BaseUtility <|-- SiemensUtility
    SiemensMachine --> SiemensUtility
    SiemensMachine --> SiemensMachineModel
    SiemensUtility --> SiemensProtocol
    SiemensProtocol <|-- SiemensTcpProtocol
    SiemensProtocol <|-- SiemensPpiProtocol
    SiemensController <|-- SiemensTcpController
    SiemensController <|-- SiemensPpiController
```

### Basic

Siemens protocol is based on Profibus and Profinet by Siemens, including PPI, MPI and TCP.

### Address Description

Modbus.Net.Siemens has two ways to describe address, Modbus.Net method and Siemens standard method.

But there is already had a property called DataType that shows the data type of an address in AddressUnit, so data type alphabet has been removed from both Modbus.Net method and Siemens standard method.

Following table shows the difference between them.

Standard Siemens         | Modbus.Net Method         | Siemens Standard Method |
------------------------ | ------------------------- | ----------------------- |
I0.0                     | I 0.0                     | I0.0                    |
IB0                      | I 0                       | I0                      |
V10.5                    | V 10.5                    | V10.5                   |
VB19                     | V 19                      | V19                     |
DB1.DBD22                | DB1 22                    | DB1.DB22                |
DB2.DB35.1               | DB2 35.1                  | DB2.DB35.1              |

### Address Encoding

Encoding of Modbus.Net.Siemens is the same as Siemens.

### Sub Address

Sub Address in Modbus.Net.Siemens is the same as Siemens.

Byte length is always 1.
