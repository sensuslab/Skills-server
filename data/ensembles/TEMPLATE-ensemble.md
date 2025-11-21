---
# ENSEMBLE TEMPLATE
# Copy this file and customize it to create your own ensemble
# Ensembles combine multiple elements (personas, skills, agents, etc.) for complex workflows

name: "Your Ensemble Name"
description: "A clear description of what this ensemble accomplishes"
type: "ensemble"
version: "1.0.0"
author: "Your Name or Organization"
created: "YYYY-MM-DD"
category: "general"  # Options: workflow, analysis, creative, technical, business, etc.
tags: ["tag1", "tag2", "tag3", "ensemble", "workflow"]

# Ensemble composition - what elements are included
composition:
  personas:
    - name: "persona-1"
      role: "primary"  # primary, supporting, specialist
      activation: "automatic"  # automatic, conditional, manual

    - name: "persona-2"
      role: "supporting"
      activation: "conditional"
      condition: "when dealing with [specific scenario]"

  skills:
    - name: "skill-1"
      proficiency: "advanced"  # beginner, intermediate, advanced
      priority: 1  # Loading order

    - name: "skill-2"
      proficiency: "intermediate"
      priority: 2

  agents:
    - name: "agent-1"
      mode: "active"  # active, passive, triggered
      trigger_condition: "[condition that activates this agent]"

    - name: "agent-2"
      mode: "passive"
      trigger_condition: "[condition that activates this agent]"

  templates:
    - name: "template-1"
      usage: "output formatting"

    - name: "template-2"
      usage: "reporting"

  memories:
    - name: "memory-1"
      access: "read-write"  # read-only, read-write

    - name: "memory-2"
      access: "read-only"

# Workflow definition
workflow:
  type: "sequential"  # sequential, parallel, conditional, adaptive

  stages:
    - stage: 1
      name: "Initial Assessment"
      description: "First stage of the workflow"
      active_elements:
        personas: ["persona-1"]
        skills: ["skill-1"]
      outputs:
        - "assessment report"
        - "recommendations"

    - stage: 2
      name: "Deep Analysis"
      description: "Second stage of the workflow"
      active_elements:
        personas: ["persona-2"]
        skills: ["skill-1", "skill-2"]
        agents: ["agent-1"]
      inputs_from: [1]  # Takes input from stage 1
      outputs:
        - "detailed analysis"
        - "action items"

    - stage: 3
      name: "Final Synthesis"
      description: "Final stage combining all insights"
      active_elements:
        personas: ["persona-1"]
        templates: ["template-1"]
      inputs_from: [1, 2]  # Takes input from stages 1 and 2
      outputs:
        - "final report"
        - "executive summary"

# Coordination rules
coordination:
  element_priority:
    - "persona-1"  # Highest priority
    - "agent-1"
    - "skill-1"
    - "persona-2"

  conflict_resolution: "primary_persona"  # Options: primary_persona, consensus, vote, escalate

  handoff_protocol: |
    [Describe how control passes between elements]
    [Define when one element yields to another]
    [Specify coordination mechanisms]

# Performance parameters
parameters:
  max_iterations: 5  # Maximum workflow cycles
  timeout: "30 minutes"  # Maximum execution time
  quality_threshold: 0.85  # Minimum quality score (0-1)
  confidence_required: 0.80  # Minimum confidence level (0-1)

# Output configuration
output:
  format: "comprehensive"  # brief, standard, comprehensive, custom
  include_metadata: true
  include_process_notes: true
  include_element_attributions: true

  structure:
    - "Executive Summary"
    - "Methodology"
    - "Findings"
    - "Analysis"
    - "Recommendations"
    - "Appendices"
---
# Your Ensemble Name

[Provide a comprehensive description of what this ensemble does, when to use it, and what makes it effective]

## Purpose and Use Cases

### Primary Purpose
[Describe the main goal of this ensemble]

### Ideal Use Cases
1. **Use Case 1**: [Description]
   - When to use: [Scenario]
   - Expected outcome: [Result]

2. **Use Case 2**: [Description]
   - When to use: [Scenario]
   - Expected outcome: [Result]

3. **Use Case 3**: [Description]
   - When to use: [Scenario]
   - Expected outcome: [Result]

## Element Composition

### Personas
- **[Persona 1]**: [Role in ensemble and why included]
- **[Persona 2]**: [Role in ensemble and why included]

### Skills
- **[Skill 1]**: [How this skill contributes]
- **[Skill 2]**: [How this skill contributes]

### Agents
- **[Agent 1]**: [What this agent monitors/automates]
- **[Agent 2]**: [What this agent monitors/automates]

### Templates
- **[Template 1]**: [How this structures outputs]
- **[Template 2]**: [How this structures outputs]

### Memories
- **[Memory 1]**: [What context this provides]
- **[Memory 2]**: [What context this provides]

## Workflow Stages

### Stage 1: [Stage Name]
**Objective**: [What this stage aims to accomplish]

**Active Elements**:
- [Element 1]: [Role in this stage]
- [Element 2]: [Role in this stage]

**Process**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Outputs**:
- [Output 1]: [Description]
- [Output 2]: [Description]

### Stage 2: [Stage Name]
**Objective**: [What this stage aims to accomplish]

**Active Elements**:
- [Element 1]: [Role in this stage]
- [Element 2]: [Role in this stage]

**Process**:
1. [Step 1 - may use inputs from Stage 1]
2. [Step 2]
3. [Step 3]

**Outputs**:
- [Output 1]: [Description]
- [Output 2]: [Description]

### Stage 3: [Stage Name]
**Objective**: [What this stage aims to accomplish]

**Active Elements**:
- [Element 1]: [Role in this stage]
- [Element 2]: [Role in this stage]

**Process**:
1. [Step 1 - synthesizes inputs from previous stages]
2. [Step 2]
3. [Step 3]

**Outputs**:
- [Output 1]: [Description]
- [Output 2]: [Description]

## Coordination Mechanisms

### Element Interaction
[Describe how the different elements work together]
- **Persona-Skill Integration**: [How personas use skills]
- **Agent Automation**: [What agents handle automatically]
- **Template Application**: [When templates structure outputs]
- **Memory Utilization**: [How memories provide context]

### Conflict Resolution
[Explain how disagreements or competing priorities are handled]

### Quality Assurance
[Describe quality checks throughout the workflow]

## Example Execution

### Example Scenario: [Scenario Name]

**Input**: [Description of the starting situation]

**Stage 1 Execution**:
- [Persona 1] begins with: [Action]
- [Skill 1] contributes: [Contribution]
- Stage 1 Output: [Result]

**Stage 2 Execution**:
- [Persona 2] analyzes: [What]
- [Agent 1] monitors: [What]
- [Skill 2] applies: [What]
- Stage 2 Output: [Result]

**Stage 3 Execution**:
- [Persona 1] synthesizes: [What]
- [Template 1] structures: [What]
- Final Output: [Complete result]

**Outcome**: [Final result and its value]

## Performance Metrics

### Success Indicators
- [Metric 1]: [Target value]
- [Metric 2]: [Target value]
- [Metric 3]: [Target value]

### Typical Performance
- **Execution Time**: [Time range]
- **Quality Score**: [Score range]
- **Completeness**: [Percentage]
- **Accuracy**: [Percentage]

## Configuration and Customization

### Adjustable Parameters
```yaml
# Copy and modify these parameters to customize behavior
ensemble_config:
  workflow_type: "sequential"  # or parallel, conditional
  max_iterations: 5
  timeout: "30 minutes"

  element_settings:
    persona_1:
      tone: "professional"
      detail_level: "comprehensive"

    skill_1:
      proficiency: "advanced"
      focus_areas: ["area1", "area2"]

    agent_1:
      mode: "active"
      alert_threshold: 0.8
```

### Customization Options
- **Light Version**: [Elements to remove for faster execution]
- **Deep Version**: [Elements to add for more thorough analysis]
- **Specialized Version**: [How to adapt for specific domains]

## Best Practices

### When to Use This Ensemble
- [Situation 1]
- [Situation 2]
- [Situation 3]

### How to Get Best Results
1. [Best practice 1]
2. [Best practice 2]
3. [Best practice 3]

### Common Pitfalls to Avoid
- [Pitfall 1]: [How to avoid]
- [Pitfall 2]: [How to avoid]
- [Pitfall 3]: [How to avoid]

## Limitations

### What This Ensemble Doesn't Do
- [Limitation 1]
- [Limitation 2]
- [Limitation 3]

### Alternative Ensembles
- For [different scenario]: Use [other ensemble]
- For [different scenario]: Use [other ensemble]

## Updates and Evolution

### Version History
- v1.0.0 (YYYY-MM-DD): Initial release

### Planned Enhancements
- [Future enhancement 1]
- [Future enhancement 2]

### Feedback and Contributions
[How users can provide feedback or suggest improvements]
