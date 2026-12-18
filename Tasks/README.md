# Task Force tasks

The four pillars are merged into two groups. Nine tasks start in January 2027; standardization and the Catena-X exchange run across both groups. Version of December 18, 2026.

## Structure

```mermaid
flowchart LR
    classDef tf fill:#1F3A5F,stroke:#1F3A5F,color:#FFFFFF
    classDef group fill:#DCE6F2,stroke:#1F3A5F,color:#1F3A5F
    classDef ready fill:#E6F4EA,stroke:#2E7D32,color:#1B5E20
    classDef later fill:#FFFFFF,stroke:#9E9E9E,color:#616161,stroke-dasharray:4 3

    TF["Task Force on<br/>Data Spaces and AI"]:::tf

    TF --> GA["Group A<br/>Trust and technology<br/>(Pillars 1 and 2 merged)"]:::group
    TF --> GB["Group B<br/>Use cases and AI testbed<br/>(Pillars 3 and 4 merged)"]:::group
    TF --> GX["Across both groups"]:::group

    GA --> T11["1.1 Trust mechanism mapping"]:::ready
    GA --> T14["1.4 Governance note"]:::ready
    GA --> T21["2.1 Reference pattern"]:::ready
    GA --> T22["2.2 MCP and A2A gap analysis"]:::ready
    GA -.-> T13["1.3 Gaia-X alignment"]:::later
    GA -.-> T15["1.5 Risks and mitigations"]:::later

    GB --> T31["3.1 Shared template"]:::ready
    GB --> T32["3.2 First 10 use cases"]:::ready
    GB --> T33["3.3 One-page value case"]:::ready
    GB --> T42["4.2 AI testbed scenarios"]:::ready
    GB --> T43["4.3 AI testbed demo plan"]:::ready

    GX -.-> X1["X.1 Standardization needs"]:::later
    GX -.-> X2["X.2 Catena-X exchange"]:::later
```

Green: ready to start (three or more members). Dashed: starts as soon as three members join. The structure stays flexible.

## Timeline

| When | What |
|---|---|
| Until the kickoff | Interested members check the initial working document of their task and agree on who coordinates |
| Week of January 11, 2027 | Kickoff of each ready task |
| February to mid-March 2027 | Each group meets for 30 minutes every two weeks |
| March 26, 2027 | Each task shows a first draft or a short status |

## Who works on what

● member · ★ offered to coordinate

| Member | 1.1 | 1.4 | 2.1 | 2.2 | 3.1 | 3.2 | 3.3 | 4.2 | 4.3 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Achim Meyer (Sphin-X) | ● | ★ | | | | ● | ● | | |
| Akira Sakaino (NTT DOCOMO BUSINESS) | ● | ● | | | ● | ● | | ● | ● |
| Chris Langdon (T-Systems) | | | | | | | | ★ | |
| Crispin Niebel (Mobility Data Space) | | | ● | ● | ● | | | | ● |
| Felix Dreher (SICK AG) | | ● | | ● | | ● | ● | | |
| Giuseppe Zangari (Aruba) | | ● | | | | | ★ | | |
| Haluk Inanmis (INTED) | ● | | | ● | | | | | |
| Harris Niavis (Inlecom Innovation) | ● | | ● | | | | | | |
| Muhammad Ali (ARDC) | | | ● | ● | ● | | ● | | ● |
| Reinhold Achatz (IDSA Board) | | ● | | | | | | | |
| Sohvi Virkkula (VTT) | | ● | | | ● | ● | | ● | |
| Yasser Mohammad (NEC) | | | | ● | | | | ● | ● |
| **People per task** | **4** | **6** | **3** | **5** | **4** | **4** | **4** | **4** | **4** |

Lenny Hofmann (T-Systems) stands in for Chris on the AI testbed. Also offered help on the AI testbed: Johannes Schramm and Giuseppe Zangari.

Yasser Mohammad (NEC) joins X.2 Catena-X exchange and offers to coordinate it, as co-lead of the Catena-X Trusted AI expert group.

## Working documents

| # | Task | Word (Teams) | GitHub |
|---|---|---|---|
| 1.1 | Trust mechanism mapping | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B25B7AF5E-0009-4E18-90D6-1334EA6D05DA%7D&action=default) | [#3](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/3) |
| 1.4 | Governance note | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B9D7ECCCA-EFE0-444A-9DE9-FEBEB396DB01%7D&action=default) | [#4](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/4) |
| 2.1 | Reference pattern | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B08D86E72-D35E-45BD-A192-72DBF7E8943E%7D&action=default) | [#5](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/5) |
| 2.2 | MCP and A2A gap analysis | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B2EE92B32-4DD0-4DA9-9003-59555DF49560%7D&action=default) | [#6](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/6) |
| 3.1 | Shared template | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7BF5060C3F-A99C-4464-AD97-1485505450A6%7D&action=default) | [#7](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/7) |
| 3.2 | First 10 use cases | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B83596C93-E40B-48A1-AE1D-5F6DF77CC807%7D&action=default) | [#8](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/8) |
| 3.3 | One-page value case | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B3FC09206-1AD2-4829-BA65-80C9A3BD7B1B%7D&action=default) | [#9](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/9) |
| 4.2 | AI testbed scenarios | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B56FD0782-2D7F-4922-983A-EE7903DF5022%7D&action=default) | [#10](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/10) |
| 4.3 | AI testbed demo plan | [Open](https://digitalhubeu.sharepoint.com/sites/TaskForceAIandDataSpaces/_layouts/15/Doc.aspx?sourcedoc=%7B240B1481-D308-4EC6-ADA1-D21E57690100%7D&action=default) | [#11](https://github.com/International-Data-Spaces-Association/Task-Force-Data-Spaces-and-AI/issues/11) |

Task members have edit access to their Word documents. For access problems or to join a task, contact Anil.

## Dependencies

First draft, for discussion at the meeting on January 15, 2027. Tasks run in parallel and share interim results; none waits for another to finish. The arrows show which result one task hands to another.

```mermaid
flowchart LR
    classDef a fill:#DCE6F2,stroke:#1F3A5F,color:#1F3A5F
    classDef b fill:#E6F4EA,stroke:#2E7D32,color:#1B5E20
    classDef ext fill:#FFFFFF,stroke:#9E9E9E,color:#616161,stroke-dasharray:4 3

    subgraph GA["Group A · Trust and technology"]
        T11["1.1 Trust mechanism mapping"]:::a
        T22["2.2 MCP and A2A gap analysis"]:::a
        T21["2.1 Reference pattern"]:::a
        T14["1.4 Governance note"]:::a
    end

    subgraph GB["Group B · Use cases and AI testbed"]
        T31["3.1 Shared template"]:::b
        T32["3.2 First 10 use cases"]:::b
        T33["3.3 One-page value case"]:::b
        T42["4.2 AI testbed scenarios"]:::b
        T43["4.3 AI testbed demo plan"]:::b
    end

    X1["X.1 Standardization needs"]:::ext
    TB["AI testbed"]:::ext

    T11 -->|gap list| T14
    T11 -->|gap list| T21
    T11 -->|findings| T22
    T22 -->|gap list| T21
    T21 -->|pattern| T14
    T21 -->|pattern| T42
    T21 -->|components| T43
    T31 -->|template| T32
    T31 -->|template| T42
    T31 -->|template| T43
    T32 -->|examples| T33
    T32 -->|candidate cases| T42
    T42 -->|shortlist| T43
    T42 -.->|test scenarios| TB
    T21 -.->|open points| X1
    T22 -.->|gaps| X1
```

Dashed: X.1 starts as soon as three members join; the AI testbed runs outside the Task Force.

| From | To | Hands over | Members in both tasks |
|---|---|---|---|
| 1.1 Trust mechanism mapping | 1.4 Governance note | Gap list | Achim, Akira |
| 1.1 Trust mechanism mapping | 2.1 Reference pattern | Gap list | Harris |
| 1.1 Trust mechanism mapping | 2.2 MCP and A2A gap analysis | Findings on identity and delegation | Haluk |
| 2.2 MCP and A2A gap analysis | 2.1 Reference pattern | Gap list | Crispin, Muhammad |
| 2.1 Reference pattern | 1.4 Governance note | Reference pattern | **None yet** |
| 2.1 Reference pattern | 4.2 AI testbed scenarios | Reference pattern | **None yet** |
| 2.1 Reference pattern | 4.3 AI testbed demo plan | Components | Crispin, Muhammad |
| 3.1 Shared template | 3.2 First 10 use cases | Template | Akira, Sohvi |
| 3.1 Shared template | 4.2 AI testbed scenarios | Template | Akira, Sohvi |
| 3.1 Shared template | 4.3 AI testbed demo plan | Template | Akira, Crispin, Muhammad |
| 3.2 First 10 use cases | 3.3 One-page value case | Examples | Achim, Felix |
| 3.2 First 10 use cases | 4.2 AI testbed scenarios | Candidate cases | Akira, Sohvi |
| 4.2 AI testbed scenarios | 4.3 AI testbed demo plan | Shortlist | Akira, Yasser |

How we handle them:

- Members who are in both tasks carry results across. Where no member is shared, the two coordinators agree who keeps the link.
- To flag a dependency, comment on the other task's working document. For comment access, contact Anil.
- Tasks 1.1 and 3.1 each feed three other tasks, so their early drafts matter most.

## How we work

- A task starts as soon as three members join; one of them coordinates.
- Common basis: the data space concept, the Dataspace Protocol (DSP) and the Decentralized Claims Protocol (DCP). The Eclipse Dataspace Components (EDC) are one reference implementation among others.
- Each data space governance authority (DSGA) decides on the trust framework of its data space.
- Task Force outputs are aligned with the IDSA standardization paper and the AI testbed.
