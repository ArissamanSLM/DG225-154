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
%%{init: {"theme": "Dark", "themeVariables": { "background": "transparent" }}}%%
flowchart LR 
    title[Cursed Battle Logic]
    A(Start) --> B(Battle)
    B --> C{Win?}
    C --Yes--> D(Collect rewards/consequences)
    D --> H(go to next level of cursed)
    D --> B
    C --> f{Revive?}
    f -- yes --> G{Is it reviveable?}
    G -- No --> E
    G -- Yes --> B
    f --No --> E
    C --No --> E(GameOver show your CurrentScore/MaxScore)

    %% Styling Nodes
    style A fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style B fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style D fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style H fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style f fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style G fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#E53935,stroke:#333,stroke-width:2px,color:#fff

    %% Make arrows white
    linkStyle default stroke:#4358ff,stroke-width:2px;
```
