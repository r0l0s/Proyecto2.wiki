# Diagrama de Arquitectura

```mermaid
flowchart TB

    subgraph UI["UI Layer (WinForms)"]
        MF["MainForm"]
        FDC["FamilyDataControl"]
        FMC["FamilyManagerControl"]
        MMC["MemberManagerControl"]
    end

    subgraph Core["Core Logic Layer"]
        subgraph FT["FamilyTree Module"]
            FT_C["FamilyTree"]
            FT_N["FamilyTreeNode"]
            FT_P["Person"]
        end

        subgraph GG["Geographic Graph Module"]
            GG_G["GeographicGraph"]
        end
    end

    subgraph Persistence["Persistence Layer"]
        DM_I["ITreeDataManager"]
        DM_F["FileTreeDataManager"]
    end

    subgraph External["External Libraries"]
        GMap["GMap.NET"]
        JSON["System.Text.Json"]
    end

    %% Relaciones UI
    MF --> FDC
    MF --> FMC
    MF --> MMC

    %% UI interactúa con lógica central
    UI --> FT_C
    UI --> GG_G
    UI --> DM_F

    %% Relaciones internas del FamilyTree
    FT_C --> FT_N
    FT_N --> FT_P

    %% FamilyTree usa persistencia
    FT_C --> DM_I
    DM_F --> DM_I
    DM_F --> JSON

    %% GeographicGraph usa datos del FamilyTree
    GG_G --> FT_P

    %% GeographicGraph usa GMap.NET
    GG_G --> GMap
