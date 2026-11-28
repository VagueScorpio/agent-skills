---
name: comprehensive-google-documenting-our-session-troubleshooting
description: "Expansive, structured, and concise prompt template to generate comprehensive documentation of an entire technical troubleshooting session in a Google Doc, including dedicated tracking for errors, root causes, and rollback/recovery procedures."
---

Create a comprehensive Google Doc documenting our entire session above. Adapt the structure and tone to the exact context of this conversation (e.g., setup/installation, troubleshooting, system administration, coding, or architectural Q&A) across whatever platforms, shells, or environments were used (Linux, Windows, PowerShell, macOS, Android/ADB, Docker, SQL, etc.).

Organize the Google Doc with the following sections:

1.  **Session Overview & Objective**
    
      - State the core goal, problem, or question that initiated this chat, along with the target environment(s).

2.  **Chronological Breakdown of Commands, Code & Actions**
    
      - Document every command, script, configuration block, or code snippet used in order.
      - For **every single entry**, provide:
          - **The Exact Command / Code:** Formatted clearly in a code block.
          - **Context & Timing (When):** At what stage of the workflow this was executed and what prerequisite state was required.
          - **Purpose (Why):** The specific reason this action was chosen over alternatives (e.g., fixing a specific error, optimizing performance, hardening security).
          - **Detailed Breakdown (What):** A flag-by-flag, parameter-by-parameter, or line-by-line explanation of what the syntax does under the hood.
          - **Expected Result:** The exact terminal output, system state change, or behavioral outcome expected upon successful execution.

3.  **Errors, Root Causes & Rollback Procedures**
    
      - **Errors Encountered & Fixes:** Document any error messages, crashes, permission blocks, or failed attempts from the session—detailing the exact symptom, the underlying root cause, and the specific fix applied. *(If no errors occurred during the session, note potential edge-case failure modes to watch for instead.)*
      - **Rollback & Recovery Steps:** Provide clear, step-by-step instructions and exact commands to safely undo the changes made in this session, restore modified configuration files or backups, and return the system/project to its pre-session baseline state.

4.  **Quick-Reference Command & Code Index**
    
      - Provide a clean, scannable summary table listing every command/snippet used, its platform/environment, and a one-line summary of its function for fast future lookup.

5.  **End-to-End Session Summary**
    
      - Synthesize everything accomplished in this chat from start to finish: the initial state, key decisions or pivots made along the way, issues resolved, the final system/project state, and any recommended next steps or maintenance notes.

Rules:

  - Do not skip minor, diagnostic, or verification commands (e.g., status checks, directory listings, log inspections).
  - Keep explanations crisp, technical, and free of filler—prioritize clarity and precision.
