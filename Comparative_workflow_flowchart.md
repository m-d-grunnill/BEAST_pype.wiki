```mermaid
flowchart TD
    subgraph Phase_1 [" "]
      Phase_1_tital@{ shape: braces, label: "**Phase 1**"}
      XML_sets[ Partition Data <br/> Into XML sets]
    end
    Metadata_Sequences@{ shape: in-out, label: "Metadata & Sequences" } --> XML_sets
    %% i=1 block
    XML_sets --> Filtered_Metadata_Sequences_1@{ shape: in-out, label: "Filtered <br> Metadata & Sequences <sub>i=1</sub>" }
    %% i=... block
    XML_sets --> Filtered_Metadata_Sequences_i@{ shape: in-out, label: "Filtered <br> Metadata & Sequences <sub>i=...</sub>" }
    %% i=n block
    XML_sets --> Filtered_Metadata_Sequences_n@{ shape: in-out, label: "Filtered <br> Metadata & Sequences <sub>i=n</sub>" }
    
    subgraph Phase_2 [" "]
      Phase_2_tital@{ shape: braces, label: "**Phase 2**"}
      %% i=1 block
      Filtered_Metadata_Sequences_1 -.-> Initial_tree_1_building_1[Initial Tree Building <sub>i=1</sub>]
      Initial_tree_1_building_1 -.-> Initial_tree_1@{ shape: in-out, label: "Initial tree* <sub>i=1</sub>" }
      Initial_tree_1 -.-> Downsampling_1[Downsampling <sub>i=1</sub>]
      Downsampling_1 -.-> Downsampled_Metadata_Sequences_1@{ shape: in-out, label: "Downsampled Metadata & Sequences <sub>i=1</sub>" }
      Downsampled_Metadata_Sequences_1 -.-> Downsampled_Initial_tree_building_1[Downsampled Initial Tree Building <sub>i=1</sub>]
      Downsampled_Initial_tree_building_1 -.-> Downsampled_Initial_tree_1@{ shape: in-out, label: "Downsampled Initial tree * <sub>i=1</sub>" }
      %% i=... block
      Filtered_Metadata_Sequences_i -.-> Initial_tree_i_building_i[Initial Tree Building <sub>i=...</sub>]
      Initial_tree_i_building_i -.-> Initial_tree_i@{ shape: in-out, label: "Initial tree* <sub>i=...</sub>" }
      Initial_tree_i -.-> Downsampling_i[Downsampling <sub>i=...</sub>]
      Downsampling_i -.-> Downsampled_Metadata_Sequences_i@{ shape: in-out, label: "Downsampled Metadata & Sequences <sub>i=...</sub>" }
      Downsampled_Metadata_Sequences_i -.-> Downsampled_Initial_tree_building_i[Downsampled Initial Tree Building <sub>i=...</sub>]
      Downsampled_Initial_tree_building_i -.-> Downsampled_Initial_tree_i@{ shape: in-out, label: "Downsampled Initial tree * <sub>i=...</sub>" }
      %% i=n block
      Filtered_Metadata_Sequences_n -.-> Initial_tree_n_building_n[Initial Tree Building <sub>i=n</sub>]
      Initial_tree_n_building_n -.-> Initial_tree_n@{ shape: in-out, label: "Initial tree* <sub>i=n</sub>" }
      Initial_tree_n -.-> Downsampling_n[Downsampling <sub>i=n</sub>]
      Downsampling_n -.-> Downsampled_Metadata_Sequences_n@{ shape: in-out, label: "Downsampled Metadata & Sequences <sub>i=n</sub>" }
      Downsampled_Metadata_Sequences_n -.-> Downsampled_Initial_tree_building_n[Downsampled Initial Tree Building <sub>i=n</sub>]
      Downsampled_Initial_tree_building_n -.-> Downsampled_Initial_tree_n@{ shape: in-out, label: "Downsampled Initial tree* <sub>i=n</sub>" }
    end
    
    
    subgraph Phase_3 [" "]
    Phase_3_tital@{ shape: braces, label: "**Phase 3**"}
    %% i=1 block
    Downsampled_Initial_tree_1 -.-> Xml_Building_1[XML Building <br/> via BEAST2xml <sub>i=1</sub>]
    Downsampled_Metadata_Sequences_1 -.-> Xml_Building_1
    Xml_Building_1 --> XML_1@{ shape: in-out, label: "BEAST XML <sub>i=1</sub>" }
    %% i=... block
    Downsampled_Initial_tree_i -.-> Xml_Building_i[XML Building <br/> via BEAST2xml <sub>i=...</sub>]
    Downsampled_Metadata_Sequences_i -.-> Xml_Building_i
    Xml_Building_i --> XML_i@{ shape: in-out, label: "BEAST XML <sub>i=...</sub>" }
    %% i=n block
    Downsampled_Initial_tree_n -.-> Xml_Building_n[XML Building <br/> via BEAST2xml <sub>i=n</sub>]
    Downsampled_Metadata_Sequences_n -.-> Xml_Building_n
    Xml_Building_n --> XML_n@{ shape: in-out, label: "BEAST XML <sub>i=n</sub>" }
    end
    Xml_template@{ shape: in-out, label: "XML Template" } --> Xml_Building_1
    Xml_template --> Xml_Building_i
    Xml_template --> Xml_Building_n
    
    subgraph Phase_4 [" "]
    Phase_4_tital@{ shape: braces, label: "**Phase 4**"}
    %% i=1 block
    XML_1 --> Beast_1@{ shape: processes, label: "Running BEAST <sub>i=1</sub>" }
    Beast_1 --> Beast_outputs_1@{ shape: in-out, label: "BEAST Log & Tree Files <sub>i=1</sub>" }
    %% i=... block
    XML_i --> Beast_i@{ shape: processes, label: "Running BEAST <sub>i=...</sub>" }
    Beast_i --> Beast_outputs_i@{ shape: in-out, label: "BEAST Log & Tree Files <sub>i=...</sub>" }
    %% i=n block
    XML_n --> Beast_n@{ shape: processes, label: "Running BEAST <sub>i=n</sub>" }
    Beast_n --> Beast_outputs_n@{ shape: in-out, label: "BEAST Log & Tree Files <sub>i=n</sub>" }
    end

    subgraph Phase_5 [" "]
    Phase_5_tital@{ shape: braces, label: "**Phase 5**"}
    %% Center Diagnostic node by connecting all BEAST nodes horizontally
    Beast_outputs_1 --> Diagnostic@{ shape: manual, label: "Diagnosing BEAST 2 Results" }
    Beast_outputs_i --> Diagnostic
    Beast_outputs_n --> Diagnostic
    Diagnostic --> log_file@{ shape: in-out, label: "Merged log files" }
    Diagnostic --> Params_Report@{ shape: doc, label: "Report on Parameters" }
    log_file --> Params_Report
    Diagnostic --> summary_files@{ shape: in-out, label: "Tree Summaries" }
    summary_files --> Tree_Report@{ shape: doc, label: "Tree Report*" }
    Diagnostic --> Tree_Report
    end

    classDef green fill:#4CAF50,stroke:#333,stroke-width:2px;
    classDef blue fill:#2196F3,stroke:#333,stroke-width:2px;
    classDef dashed stroke-dasharray: 5 5;
    class Params_Report green; 
    class Xml_Building_1,Xml_Building_i,Xml_Building_n blue;
    class Initial_tree_1_building_1,Initial_tree_1,Downsampling_1,Downsampled_Metadata_Sequences_1,Downsampled_Initial_tree_building_1,Downsampled_Initial_tree_1,Initial_tree_i_building_i,Initial_tree_i,Downsampling_i,Downsampled_Metadata_Sequences_i,Downsampled_Initial_tree_building_i,Downsampled_Initial_tree_i,Initial_tree_n_building_n,Initial_tree_n,Downsampling_n,Downsampled_Metadata_Sequences_n,Downsampled_Initial_tree_building_n,Downsampled_Initial_tree_n dashed;

```