~~~markdown
# LogSentinel System Architecture

1. Class Diagram
This diagram outlines the separation of concerns between our core modules.

```mermaid
classDiagram
    class LogParser {
        +String filepath
        +parse_file() List~Dict~
        -extract_regex(String line) Dict
    }
    class PayloadAnalyzer {
        +List~String~ sqli_patterns
        +List~String~ xss_patterns
        +scan_request(String request) String
    }
    class ThreatIntelAPI {
        +String api_key
        +check_ip(String ip_address) Dict
    }
    class Reporter {
        +generate_summary(List findings)
    }

    LogParser --> PayloadAnalyzer : Sends parsed requests
    LogParser --> ThreatIntelAPI : Sends extracted IPs
    PayloadAnalyzer --> Reporter : Sends flagged IoCs
    ThreatIntelAPI --> Reporter : Sends threat scores

2. Execution Sequence Diagram
This traces the asynchronous pipeline from raw file ingestion to the final generated threat report.

sequenceDiagram
    participant User
    participant Parser as LogParser
    participant Analyzer as PayloadAnalyzer
    participant API as ThreatIntelAPI
    participant Report as Reporter

    User->>Parser: Provide access.log file
    Parser->>Parser: Regex Extraction (IP, Request)
    Parser->>Analyzer: Pass structured HTTP requests
    Analyzer-->>Parser: Return flagged vulnerabilities (SQLi/XSS)
    Parser->>API: Async Check (IP Addresses)
    API-->>Parser: Return Threat Scores
    Parser->>Report: Aggregate Findings
    Report-->>User: Output JSON/Terminal Summary