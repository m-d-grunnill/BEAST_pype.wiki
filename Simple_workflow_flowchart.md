```mermaid
flowchart TD
    Metadata_Sequences@{ shape: in-out, label: "Metadata & Sequences" } -.-> Initial_tree_building[Initial Tree Building]
    subgraph Phase_2 [" "]
      Phase_2_tital@{ shape: braces, label: "**Phase 2**"}
      Initial_tree_building -.-> Initial_tree@{ shape: in-out, label: "Initial tree*" }
      Initial_tree -.-> Downsampling[Downsampling]
      Downsampling -.-> Downsampled_Metadata_Sequences@{ shape: in-out, label: "Downsampled Metadata & Sequences" }
      Downsampled_Metadata_Sequences -.-> Downsampled_Initial_tree_building[Downsampled Initial Tree Building]
      Downsampled_Initial_tree_building -.-> Downsampled_Initial_tree@{ shape: in-out, label: "Downsampled Initial tree*" }
    end
    subgraph Phase_3 [" "]
      Phase_3_tital@{ shape: braces, label: "**Phase 3**"}
      Downsampled_Metadata_Sequences -.-> Xml_Building
      Downsampled_Initial_tree -.-> Xml_Building
      Xml_Building -.-> XML@{ shape: in-out, label: "BEAST XML" }
    end
    Xml_template@{ shape: in-out, label: "XML Template" } -.-> Xml_Building

    subgraph Phase_4 [" "]
    Phase_4_tital@{ shape: braces, label: "**Phase 4**"}
    XML --> Beast@{ shape: processes, label: "Running BEAST" }
    Beast --> Beast_outputs@{ shape: in-out, label: "BEAST Log & Tree Files" }
    end
    
    subgraph Phase_5 [" "]
      Phase_5_tital@{ shape: braces, label: "**Phase 5**"}
      Beast_outputs --> Diagnostic@{ shape: manual, label: "Diagnosing BEAST 2 Results" }
      Diagnostic --> log_file@{ shape: in-out, label: "Merged log file" }
      Diagnostic --> Params_Report@{ shape: doc, label: "Report on Parameters" }
      log_file --> Params_Report
      Diagnostic --> summary_file@{ shape: in-out, label: "Tree summary" }
      summary_file --> Tree_Report@{ shape: doc, label: "Tree Report*" }
      Diagnostic --> Tree_Report
    end
    classDef green fill:#4CAF50,stroke:#333,stroke-width:2px;
    classDef blue fill:#2196F3,stroke:#333,stroke-width:2px;
    classDef dashed stroke-dasharray: 5 5;
    class Params_Report green; 
    class Xml_Building blue;
    class Initial_tree_building,Initial_tree,Downsampling,Xml_Building,Downsampled_Metadata_Sequences,Downsampled_Initial_tree_building,Downsampled_Initial_tree dashed;
    class Diagnostic,log_file,Params_Report,summary_file,Tree_Report phase5;

    %% Define colors for each phase
    classDef Phase_2 fill:#FFD700,stroke:#333,stroke-width:2px;      %% Gold
    classDef Phase_3 fill:#90CAF9,stroke:#333,stroke-width:2px;      %% Light Blue
    classDef Phase_4 fill:#A5D6A7,stroke:#333,stroke-width:2px;      %% Light Green
    classDef Phase_5 fill:#FFAB91,stroke:#333,stroke-width:2px;      %% Light Orange
```
