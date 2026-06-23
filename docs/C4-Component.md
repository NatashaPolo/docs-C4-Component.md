@startuml
title C4 Component Diagram - RAG Flow

rectangle "RAG API" {

  component "Document Loader" as loader
  component "Chunking Service" as chunk
  component "Embedding Service" as embed
  component "Retriever" as retrieve
  component "Prompt Builder" as prompt
}

database "Vector DB" as db
component "LLM" as llm

loader --> chunk
chunk --> embed
embed --> db
db --> retrieve
retrieve --> prompt
prompt --> llm

@enduml
