

```mermaid
flowchart TD
    Metadata@{ shape: in-out, label: "Metadata" } --> XML_sets[ Partition Data <br/> Into XML sets]
    Sequences@{ shape: in-out, label: "Sequences" } --> XML_sets
    %%Xml_template@{ shape: in-out, label: "XML Template" } --> Xml_Building_1
    %%Xml_template --> Xml_Building_i
    %%Xml_template@{ shape: in-out, label: "XML Template" } --> Xml_Building_n

    %% i=1 block
    XML_sets -.-> Initial_tree_1_building_1[Initial Tree Building <sub>i=1</sub>]
    Initial_tree_1_building_1 -.-> Initial_tree_1@{ shape: in-out, label: "Initial tree <sub>i=1</sub>" }
    Initial_tree_1 -.-> Downsampling_1[Downsampling <sub>i=1</sub>]
    Downsampling_1 -.-> Xml_Building_1[XML Building <br/> via BEAST2xml <sub>i=1</sub>]
    Xml_Building_1 --> XML_1@{ shape: in-out, label: "BEAST XML <sub>i=1</sub>" }
    XML_1 --> Beast_1@{ shape: processes, label: "Running BEAST <sub>i=1</sub>" }

    %% ... block
    XML_sets -.-> Initial_tree_i_building_i[Initial Tree Building <sub>i=...</sub>]
    Initial_tree_i_building_i -.-> Initial_tree_i@{ shape: in-out, label: "Initial tree <sub>i=...</sub>" }
    Initial_tree_i -.-> Downsampling_i[Downsampling <sub>i=...</sub>]
    Downsampling_i -.-> Xml_Building_i[XML Building <br/> via BEAST2xml <sub>i=...</sub>]

    Xml_Building_i --> XML_i@{ shape: in-out, label: "BEAST XML <sub>i=...</sub>" }
    XML_i --> Beast_i@{ shape: processes, label: "Running BEAST <sub>i=...</sub>" }

    %% n block
    XML_sets -.-> Initial_tree_n_building_n[Initial Tree Building <sub>i=n</sub>]
    Initial_tree_n_building_n -.-> Initial_tree_n@{ shape: in-out, label: "Initial tree <sub>i=n</sub>" }
    Initial_tree_n -.-> Downsampling_n[Downsampling <sub>i=n</sub>]
    Downsampling_n -.-> Xml_Building_n[XML Building <br/> via BEAST2xml <sub>i=n</sub>]
    Xml_Building_n --> XML_n@{ shape: in-out, label: "BEAST XML <sub>i=n</sub>" }
    XML_n --> Beast_n@{ shape: processes, label: "Running BEAST <sub>i=n</sub>" }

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

    classDef green fill:#4CAF50,stroke:#333,stroke-width:2px;
    classDef blue fill:#2196F3,stroke:#333,stroke-width:2px;
    classDef dashed stroke-dasharray: 5 5;
    class Params_Report green; 
    class Xml_Building_1,Xml_Building_i,Xml_Building_n blue;
    class Initial_tree_1_building_1,Initial_tree_1,Downsampling_1,Initial_tree_i_building_i,Initial_tree_i,Downsampling_i,Initial_tree_n_building_n,Initial_tree_n,Downsampling_n dashed;
```
