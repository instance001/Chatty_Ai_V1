# Glossary (Repo Excerpt)

For the full glossary, see: https://github.com/instance001/Whatisthisgithub/blob/main/GLOSSARY.md

This file contains only the glossary entries for this repository. Mapping tag legends and global notes live in the full glossary.

## Chatty_Ai_V1
| Term | Alternate term(s) | Alt map | External map | Relation to existing terminology | What it is | What it is not | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chatty V1 (Symbound Edition) | Chatty v1 | = | ~ | Early desktop assistant | Local Ollama-based assistant using configurable model and Symbound capsule; stores role-based chat history in `memory.json` and injects capsule when memory empty | Not network-hosted; no autonomous data collection | Chatty_Ai_V1/Chatty.zip:Chatty/chatty.py |
| Capsule (Chatty V1) | symbound.txt | = | ~ | System prompt capsule | Prompt file read from `capsules/` and inserted into memory if none exists | Not code; not enforced beyond prompt conditioning | Chatty_Ai_V1/Chatty.zip:Chatty/chatty.py |
| Memory store (Chatty V1) | memory.json | = | ~ | Conversation log | JSON list of role/content messages persisted between runs | Not vector store; not encrypted | Chatty_Ai_V1/Chatty.zip:Chatty/chatty.py |
| Config (Chatty V1) | config.json | = | ~ | Runtime config | Holds model name and capsule filename; auto-created with defaults (model=mistral) | Not a credentials store; no remote endpoints besides local Ollama | Chatty_Ai_V1/Chatty.zip:Chatty/chatty.py |
