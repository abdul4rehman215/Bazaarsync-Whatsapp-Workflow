[Back to the front page](../README.md)

# Pipeline diagram

The four stages in detail: WhatsApp intake, AI parsing, validation, then data and API. The step-by-step explanation is in [architecture.md](architecture.md).

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#050814",
    "fontSize": "32px",
    "primaryTextColor": "#ffffff",
    "lineColor": "#f8fafc"
  },
  "flowchart": {
    "nodeSpacing": 42,
    "rankSpacing": 52,
    "curve": "basis"
  }
}}%%

flowchart LR

    %% =====================================================
    %% 1 · WHATSAPP INTAKE
    %% =====================================================
    subgraph INTAKE[" "]
        direction TB

        H1["📱 1 · WHATSAPP INTAKE"]

        A["👤 Shopkeeper<br/>Ramesh bought 2kg Sugar"]

        B["💬 Twilio WhatsApp<br/>Sandbox / Meta Cloud"]

        C["⚡ FastAPI Webhook<br/>POST /webhook/whatsapp<br/>From · Body"]

        H1 ==> A ==> B ==> C
    end


    %% =====================================================
    %% 2 · AI PARSING
    %% =====================================================
    subgraph PARSE[" "]
        direction TB

        H2["🧠 2 · AI PARSING"]

        D["⚙️ ingest_message()"]

        E["✨ Claude Parser<br/>Anthropic API<br/>Strict JSON"]

        F["🧾 Pydantic Validation<br/>ParsedPurchase Schema"]

        H2 ==> D ==> E ==> F
    end


    %% =====================================================
    %% 3 · VALIDATION
    %% =====================================================
    subgraph VALIDATE[" "]
        direction TB

        H3["🧪 3 · VALIDATION"]

        G{"🔎 Confidence +<br/>Completeness"}

        H["✅ PARSED<br/>Confidence ≥ 0.6<br/>Item Found"]

        I["⚠️ NEEDS REVIEW<br/>Partial Match"]

        J["❌ FAILED<br/>No Match / LLM Error"]

        H3 ==> G

        G ==> H
        G ==> I
        G ==> J
    end


    %% =====================================================
    %% 4 · DATA + API
    %% =====================================================
    subgraph DATA[" "]
        direction TB

        H4["🗃️ 4 · DATA + API"]

        K[("💾 Transactions DB<br/>SQLite / Postgres")]

        L["📋 Structured JSON Logs<br/>Correlated Request ID"]

        M["🧑‍💻 API Client<br/>curl · Postman · Dashboard"]

        N["🌐 FastAPI API<br/>Transactions · Parse · Health"]

        M ==> N
        N ==> K
    end


    %% =====================================================
    %% CROSS-STAGE FLOW
    %% =====================================================
    C ==> D
    F ==> G

    H ==> K
    I ==> K
    J ==> K

    D -.-> L


    %% =====================================================
    %% LARGE GLOSSY HEADERS
    %% =====================================================
    classDef intakeHeader fill:#172554,stroke:#60a5fa,stroke-width:7px,color:#ffffff,font-size:35px;

    classDef parseHeader fill:#4c1d95,stroke:#c084fc,stroke-width:7px,color:#ffffff,font-size:35px;

    classDef validateHeader fill:#713f12,stroke:#fbbf24,stroke-width:7px,color:#ffffff,font-size:35px;

    classDef dataHeader fill:#14532d,stroke:#4ade80,stroke-width:7px,color:#ffffff,font-size:35px;

    class H1 intakeHeader;
    class H2 parseHeader;
    class H3 validateHeader;
    class H4 dataHeader;


    %% =====================================================
    %% WHATSAPP INTAKE
    %% =====================================================
    classDef user fill:#172554,stroke:#60a5fa,stroke-width:6px,color:#ffffff,font-size:32px;

    classDef whatsapp fill:#075985,stroke:#22d3ee,stroke-width:6px,color:#ffffff,font-size:32px;

    classDef webhook fill:#0c4a6e,stroke:#38bdf8,stroke-width:6px,color:#ffffff,font-size:31px;

    class A user;
    class B whatsapp;
    class C webhook;


    %% =====================================================
    %% AI PARSING
    %% =====================================================
    classDef service fill:#312e81,stroke:#818cf8,stroke-width:6px,color:#ffffff,font-size:32px;

    classDef claude fill:#581c87,stroke:#e879f9,stroke-width:6px,color:#ffffff,font-size:32px;

    classDef schema fill:#4338ca,stroke:#a5b4fc,stroke-width:6px,color:#ffffff,font-size:31px;

    class D service;
    class E claude;
    class F schema;


    %% =====================================================
    %% VALIDATION
    %% =====================================================
    classDef decision fill:#1f2937,stroke:#f8fafc,stroke-width:6px,color:#ffffff,font-size:32px;

    classDef parsed fill:#14532d,stroke:#4ade80,stroke-width:6px,color:#ffffff,font-size:31px;

    classDef review fill:#713f12,stroke:#facc15,stroke-width:6px,color:#ffffff,font-size:31px;

    classDef failed fill:#7f1d1d,stroke:#fb7185,stroke-width:6px,color:#ffffff,font-size:31px;

    class G decision;
    class H parsed;
    class I review;
    class J failed;


    %% =====================================================
    %% DATA + API
    %% =====================================================
    classDef database fill:#065f46,stroke:#4ade80,stroke-width:7px,color:#ffffff,font-size:32px;

    classDef logs fill:#134e4a,stroke:#2dd4bf,stroke-width:6px,color:#ffffff,font-size:30px;

    classDef client fill:#7c2d12,stroke:#fb923c,stroke-width:6px,color:#ffffff,font-size:31px;

    classDef api fill:#0c4a6e,stroke:#38bdf8,stroke-width:6px,color:#ffffff,font-size:31px;

    class K database;
    class L logs;
    class M client;
    class N api;


    %% =====================================================
    %% PREMIUM GLOSSY PANELS
    %% =====================================================
    style INTAKE fill:#07121f,stroke:#60a5fa,stroke-width:4px
    style PARSE fill:#160b25,stroke:#c084fc,stroke-width:4px
    style VALIDATE fill:#181007,stroke:#fbbf24,stroke-width:4px
    style DATA fill:#07140e,stroke:#4ade80,stroke-width:4px


    %% =====================================================
    %% THICK BRIGHT CONNECTORS
    %% =====================================================
    linkStyle default stroke:#f8fafc,stroke-width:6px;
```
