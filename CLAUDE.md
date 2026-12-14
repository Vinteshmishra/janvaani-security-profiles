# Tool Calling Implementation Rules

This is an existing voice conversational AI application.

The application already supports:

* Bot configuration
* System prompts
* LLM
* Knowledge Base/RAG
* STT
* TTS
* Telephony
* Pipecat voice pipeline
* Existing function/tool calling functionality such as language switching

When implementing Tool Calling:

## Backward Compatibility

* Existing functionality must not be broken.
* Existing bots must continue to work without modification.
* Tool Calling is optional.
* Tool Calling defaults to disabled.
* Existing bot configurations without tool fields remain valid.
* Do not change existing API contracts unless strictly necessary.
* Do not modify unrelated functionality.

## Runtime

Only register customer tools when:

tool_calling_enabled == true

and the individual tool is enabled.

Do not modify the existing STT/TTS/telephony pipeline unnecessarily.

Reuse the existing Pipecat function-calling mechanism.

Do not replace the existing switch_language implementation.

## Architecture

Keep these responsibilities separate:

Bot Configuration
↓
Tool Registry
↓
LLM Function Schema
↓
Tool Handler
↓
Tool Executor
↓
Customer API
↓
Tool Result
↓
LLM
↓
TTS

## Security

Never:

* log credentials
* expose credentials to the LLM
* expose credentials in API responses
* allow unrestricted SSRF
* bypass tenant authorization
* execute destructive actions without required confirmation

## Development

Before modifying a file:

1. Inspect existing implementation.
2. Follow existing project conventions.
3. Make the smallest safe change.
4. Run relevant tests.
5. Do not refactor unrelated code.

Do not upgrade dependencies unless explicitly requested.

Do not claim tests passed unless they were actually executed.

When completing a phase, report:

* files changed
* functionality added
* tests executed
* test results
* compatibility impact
* remaining risks
