```mermaid
classDiagram
    class HJ212Machine~TKey,TUnitKey~ {
        +ST: string
        +CN: string
        +PW: string
        +MN: string
        +HJ212Machine(id, alias, connectionString, st, cn, pw, mn)
        +SetDatasAsync(MachineDataType, values)
    }
    class HJ212Utility {
        +GetDatasAsync() (not supported)
        +SetDatasAsync(startAddress, contents, originalCount)
        -Wrapper: HJ212Protocol
    }
    class HJ212Protocol {
        +LoginAsync()
        +LogoutAsync()
        +HeartbeatAsync()
        +UploadDataAsync()
        +UploadMinuteDataAsync()
        +UploadHourDataAsync()
        +UploadDayDataAsync()
        +QueryParamsAsync()
        +SetParamsAsync()
        +SetTimeAsync()
        +RestartAsync()
        +CalibrateAsync()
        +RequestInstantDataAsync()
    }
    class HJ212ProtocolLinker {
        +SendReceiveAsync(byte[])
    }
    class HJ212Controller {
        +HJ212Controller(ip, port)
    }

    BaseMachine <|-- HJ212Machine
    BaseUtility <|-- HJ212Utility
    HJ212Machine --> HJ212Utility
    HJ212Utility --> HJ212Protocol
    HJ212Protocol --> HJ212ProtocolLinker
    HJ212ProtocolLinker --> TcpProtocolLinker
    HJ212Controller --> NoResponseController
```

### Basic Concept

HJ 212-2025 is the Chinese environmental monitoring data transmission standard issued by the Ministry of Ecology and Environment (MEE).

### System Types (ST)

| ST Value | Description |
|----------|-------------|
| 20 | Pollution source online monitoring system |
| 31 | Water quality monitoring system |
| 32 | Flue gas monitoring system |
| 33 | Ambient air quality monitoring system |

### Command Codes (CN)

| CN Value | Description |
|----------|-------------|
| 1001 | Login |
| 1002 | Logout |
| 1005 | Heartbeat |
| 2011 | Real-time data upload |
| 2021 | Minute data upload |
| 2031 | Hour data upload |
| 2041 | Day data upload |
| 2051 | Month data upload |
| 2061 | Year data upload |
| 3011–3071 | Device control (query/set/restart/calibrate) |

### Address Encoding

HJ212 uses key-value pair transmission (e.g., `DataTime=20250521164800;0002=7.2-0`), so there is no traditional address concept. HJ212Machine supports write operations (`SetDatasAsync`) only — `GetDatasAsync` throws `NotImplementedException`.
