

```mermaid
flowchart LR
    Metadata@{ shape: in-out, label: "Metadata" } -.-> Initial_tree_building[Initial Tree Building]
    Sequences@{ shape: in-out, label: "Sequences" } -.-> Initial_tree_building
    


    subgraph Phase_2 [Phase 2]
      Initial_tree_building -.-> Initial_tree@{ shape: in-out, label: "Initial tree" }
      Initial_tree -.-> Downsampling[Downsampling]
    end
    subgraph Phase_3 [Phase 3]
      Downsampling[Downsampling] -.-> Xml_Building[XML Building <br/> via BEAST2xml]
      
    end
    Xml_template@{ shape: in-out, label: "XML Template" } -.-> Xml_Building
    subgraph Phase_4 [Phase 4]
    Xml_Building -.-> XML@{ shape: in-out, label: "BEAST XML" }
    XML --> Beast@{ shape: processes, label: "Running BEAST" }
    end
    
    subgraph Phase_5 [Phase 5]
      Beast --> Diagnostic@{ shape: manual, label: "Diagnosing BEAST 2 Results" }
      Diagnostic --> log_file@{ shape: in-out, label: "Merged log file" }
      Diagnostic --> Params_Report@{ shape: doc, label: "Report on Parameters" }
      log_file --> Params_Report
      Diagnostic --> MCC_file@{ shape: in-out, label: "MCC summary" }
      MCC_file --> Tree_Report@{ shape: doc, label: "Tree Report" }
      Diagnostic --> Tree_Report
    end
    classDef green fill:#4CAF50,stroke:#333,stroke-width:2px;
    classDef blue fill:#2196F3,stroke:#333,stroke-width:2px;
    classDef dashed stroke-dasharray: 5 5;
    class Params_Report green; 
    class Xml_Building blue;
    class Initial_tree_building,Initial_tree,Downsampling,Xml_Building dashed;
    
    class Diagnostic,log_file,Params_Report,MCC_file,Tree_Report phase5;

    %% Define colors for each phase
    classDef Phase_2 fill:#FFD700,stroke:#333,stroke-width:2px;      %% Gold
    classDef Phase_3 fill:#90CAF9,stroke:#333,stroke-width:2px;      %% Light Blue
    classDef Phase_4 fill:#A5D6A7,stroke:#333,stroke-width:2px;      %% Light Green
    classDef Phase_5 fill:#FFAB91,stroke:#333,stroke-width:2px;      %% Light Orange

```
