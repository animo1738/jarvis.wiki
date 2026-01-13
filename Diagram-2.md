```mermaid
flowchart TD

    subgraph WakeWord["Wake Word Detection"]
        WW["wake_word.py"]
    end

    subgraph Listening["Speech Recognition"]
        LS["listen.py
Convert speech → text"]
    end

    subgraph LLM["LLM Processing"]
        CTX["Build Context
System prompt + Memory + Agenda"]
        LLMCall["ask_llm()
Query TinyLlama"]
    end

    subgraph Commands["Command Parser"]
        PARSE["commands.py
Parse JSON actions"]
        EVENT["Add Event"]
        LISTS["Add to List"]
        FALLBACK["Fallback Text Response"]
    end

    subgraph Modules["Modules"]
        REM["reminders.py"]
        LST["lists.py"]
        MEM["memory.py"]
    end

    subgraph Storage["Persistent Storage"]
        events[("events.json")]
        lists[("lists.json")]
        memory[("memory.json")]
        cache[("cache.json")]
    end

    subgraph Speech["Speech Output"]
        REWRITE["speech.py
Rewrite for speech"]
        TTS["pyttsx3
Speak"]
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
