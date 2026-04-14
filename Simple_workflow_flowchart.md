

```mermaid
flowchart TD
    Metadata@{ shape: in-out, label: "Metadata" } -.-> Initial_tree_building[Initial Tree Building]
    Sequences@{ shape: in-out, label: "Sequences" } -.-> Initial_tree_building

    Sequences@{ shape: in-out, label: "Sequences" } -.-> Initial_tree_building
    Initial_tree_building -.-> Initial_tree@{ shape: in-out, label: "Initial tree" }
    Initial_tree -.-> Downsampling[Downsampling]
    Downsampling[Downsampling] -.-> Xml_Building[XML Building <br/> via BEAST2xml]
    Xml_template@{ shape: in-out, label: "XML Template" } -.-> Xml_Building
    Xml_Building -.-> XML@{ shape: in-out, label: "BEAST XML" }
    XML --> Beast@{ shape: processes, label: "Running BEAST" }
    Beast --> Diagnostic@{ shape: manual, label: "Diagnosing BEAST 2 Results" }
    Diagnostic --> log_file@{ shape: in-out, label: "Merged log file" }
    Diagnostic --> Params_Report@{ shape: doc, label: "Report on Parameters" }
    log_file --> Params_Report
    Diagnostic --> MCC_file@{ shape: in-out, label: "MCC summary" }
    MCC_file --> Tree_Report@{ shape: doc, label: "Tree Report" }

    Diagnostic --> Tree_Report
    classDef green fill:#4CAF50,stroke:#333,stroke-width:2px;
    classDef blue fill:#2196F3,stroke:#333,stroke-width:2px;
    classDef dashed stroke-dasharray: 5 5;
    class Params_Report green; 
    class Xml_Building blue;
    class Initial_tree_building,Initial_tree,Downsampling,Xml_Building dashed;
```
