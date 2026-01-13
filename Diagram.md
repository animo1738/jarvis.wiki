
```mermaid
flowchart TD

    subgraph WakeWord["Wake Word Detection"]
        WW[wake_word.py]
    end

    subgraph Listening["Speech Recognition"]
        LS[listen.py<br/>Convert speech → text]
    end

    subgraph LLM["LLM Processing"]
        CTX[Build Context<br/>System prompt + Memory + Agenda]
        LLMCall[ask_llm()<br/>Query TinyLlama]
    end

    subgraph Commands["Command Parser"]
        PARSE[commands.py<br/>Parse JSON actions]
        EVENT[Add Event]
        LISTS[Add to List]
        FALLBACK[Fallback Text Response]
    end

    subgraph Modules["Modules"]
        REM[reminders.py]
        LST[lists.py]
        MEM[memory.py]
    end

    subgraph Storage["Persistent Storage"]
        events[(events.json)]
        lists[(lists.json)]
        memory[(memory.json)]
        cache[(cache.json)]
    end

    subgraph Speech["Speech Output"]
        REWRITE[speech.py<br/>Rewrite for speech]
        TTS[pyttsx3<br/>Speak]
    end

    WW --> LS
    LS --> CTX
    CTX --> LLMCall
    LLMCall --> PARSE

    PARSE --> EVENT
    PARSE --> LISTS
    PARSE --> FALLBACK

    EVENT --> events
    LISTS --> lists
    MEM --> memory

    PARSE --> REWRITE
    REWRITE --> TTS

```
 
