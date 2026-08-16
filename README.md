# Production Journal — [Arissaman-nanajai]

รายวิชา: Digital Game Production Management
วันที่เริ่มต้น: [23]

## เกี่ยวกับ Repository นี้

บันทึกกระบวนการเรียนรู้การจัดการ game production ตลอดภาคการศึกษา

## สิ่งที่จะพบใน Repository นี้

- บันทึกการเรียนรู้ประจ าสัปดาห์
- แบบฝึกหัด Git workshop
- เอกสารที่สร้างระหว่างเรียน

```mermaid
%%{init: { 
  "theme": "base",
  "themeVariables": { 
    "fontFamily": "arial",
    "fontSize": "16px"
  } 
}}%%
flowchart LR
    subgraph Title [CursedHero Gameplay Logic]
    direction LR
    A(Start/Idle State) --> M{Is it Encounter?}
  
    %% Core Loop (Yellow)
    M -- No --> B(Battle)
    M -- Yes --> EV(Event Encounter)
    B --> C{Win?}
    C -- Yes --> D(Collect rewards/consequences)
    EV --> D
    D --> H(Increase Cursed Level/Next Floor)
    H --> A
  
    %% Special Logic (Purple)
    C -- No --> f{Revive?}
  
    %% Revive Logic (Green)
    f -- Yes --> G{Is it reviveable?}
    G -- Yes --> B
    G -- No --> E(GameOver)
    f -- No --> E
  
    %% Game Over (Red)
    E(GameOver: Score & Cursed Level)
    end

    %% Styling Nodes
    style A fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style B fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style D fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style H fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style M fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style EV fill:#FFD700,stroke:#333,stroke-width:2px,color:#000

    style C fill:#800080,stroke:#333,stroke-width:2px,color:#fff
    style f fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style G fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#E53935,stroke:#333,stroke-width:2px,color:#fff
  
    %% Styling Links
    linkStyle default stroke:#48734A,stroke-width:2px;
```
