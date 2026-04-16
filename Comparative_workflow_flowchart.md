

```mermaid
flowchart LR
    subgraph Phase_1 [Phase 1]
      XML_sets[ Partition Data <br/> Into XML sets]
    end
    Metadata@{ shape: in-out, label: "Metadata" } --> XML_sets
    Sequences@{ shape: in-out, label: "Sequences" } --> XML_sets
    
    subgraph Phase_2 [Phase 2]
      %% i=1 block
      XML_sets -.-> Initial_tree_1_building_1[Initial Tree Building <sub>i=1</sub>]
      Initial_tree_1_building_1 -.-> Initial_tree_1@{ shape: in-out, label: "Initial tree <sub>i=1</sub>" }
      Initial_tree_1 -.-> Downsampling_1[Downsampling <sub>i=1</sub>]
      %% i=... block
      XML_sets -.-> Initial_tree_i_building_i[Initial Tree Building <sub>i=...</sub>]
      Initial_tree_i_building_i -.-> Initial_tree_i@{ shape: in-out, label: "Initial tree <sub>i=...</sub>" }
      Initial_tree_i -.-> Downsampling_i[Downsampling <sub>i=...</sub>]
      %% i=n block
      XML_sets -.-> Initial_tree_n_building_n[Initial Tree Building <sub>i=n</sub>]
      Initial_tree_n_building_n -.-> Initial_tree_n@{ shape: in-out, label: "Initial tree <sub>i=n</sub>" }
      Initial_tree_n -.-> Downsampling_n[Downsampling <sub>i=n</sub>]
    end
    
    
    subgraph Phase_3 [Phase 3]
    %% i=1 block
    Downsampling_1 -.-> Xml_Building_1[XML Building <br/> via BEAST2xml <sub>i=1</sub>]
    %% i=... block
    Downsampling_i -.-> Xml_Building_i[XML Building <br/> via BEAST2xml <sub>i=...</sub>]
    %% i=n block
    Downsampling_n -.-> Xml_Building_n[XML Building <br/> via BEAST2xml <sub>i=n</sub>]
    end
    
    subgraph Phase_4 [Phase 4]
    %% i=1 block
    Xml_Building_1 --> XML_1@{ shape: in-out, label: "BEAST XML <sub>i=1</sub>" }
    XML_1 --> Beast_1@{ shape: processes, label: "Running BEAST <sub>i=1</sub>" }
    %% i=... block
    Xml_Building_i --> XML_i@{ shape: in-out, label: "BEAST XML <sub>i=...</sub>" }
    XML_i --> Beast_i@{ shape: processes, label: "Running BEAST <sub>i=...</sub>" }
    %% i=n block
    Xml_Building_n --> XML_n@{ shape: in-out, label: "BEAST XML <sub>i=n</sub>" }
    XML_n --> Beast_n@{ shape: processes, label: "Running BEAST <sub>i=n</sub>" }
    end

    subgraph Phase_5 [Phase 5]
    %% Center Diagnostic node by connecting all BEAST nodes horizontally
    Beast_1 --> Diagnostic@{ shape: manual, label: "Diagnosing BEAST 2 Results" }
    Beast_i --> Diagnostic
    Beast_n --> Diagnostic
    Diagnostic --> log_file@{ shape: in-out, label: "Merged log files" }
    Diagnostic --> Params_Report@{ shape: doc, label: "Report on Parameters" }
    log_file --> Params_Report
    Diagnostic --> MCC_file@{ shape: in-out, label: "MCC summaries" }
    MCC_file --> Tree_Report@{ shape: doc, label: "Tree Report" }
    %%-Initial_tree_1 -.-> Tree_Report
    %%Initial_tree_i -.-> Tree_Report
    %%Initial_tree_n -.-> Tree_Report
    Diagnostic --> Tree_Report
    end

    classDef green fill:#4CAF50,stroke:#333,stroke-width:2px;
    classDef blue fill:#2196F3,stroke:#333,stroke-width:2px;
    classDef dashed stroke-dasharray: 5 5;
    class Params_Report green; 
    class Xml_Building_1,Xml_Building_i,Xml_Building_n blue;
    class Initial_tree_1_building_1,Initial_tree_1,Downsampling_1,Initial_tree_i_building_i,Initial_tree_i,Downsampling_i,Initial_tree_n_building_n,Initial_tree_n,Downsampling_n dashed;
```
