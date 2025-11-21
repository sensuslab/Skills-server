# SensusSkillsLab Element Creation Guide

Welcome to the SensusSkillsLab Element Creation Guide! This document provides comprehensive instructions for creating custom **Personas**, **Skills**, **Agents**, **Templates**, **Memories**, and **Ensembles** to customize your AI experience.

## Table of Contents

- [Overview](#overview)
- [Element Types](#element-types)
- [Getting Started](#getting-started)
- [Creating Personas](#creating-personas)
- [Creating Skills](#creating-skills)
- [Creating Agents](#creating-agents)
- [Creating Templates](#creating-templates)
- [Creating Memories](#creating-memories)
- [Creating Ensembles](#creating-ensembles)
- [Best Practices](#best-practices)
- [Testing Your Elements](#testing-your-elements)
- [Sharing and Distribution](#sharing-and-distribution)

---

## Overview

SensusSkillsLab is an extensible MCP (Model Context Protocol) server framework that enables dynamic AI customization through modular elements. Each element type serves a specific purpose in enhancing and customizing AI interactions.

### What are Elements?

Elements are modular components that define AI behavior, capabilities, and output formats. They are stored as markdown files (or YAML for memories) with structured frontmatter metadata and descriptive content.

### Element Hierarchy

```
Portfolio (Your Collection)
├── Personas       (Behavioral profiles and communication styles)
├── Skills         (Specific capabilities and expertise domains)
├── Agents         (Autonomous task performers with goals)
├── Templates      (Reusable content structures)
├── Memories       (Persistent context and information storage)
└── Ensembles      (Combined workflows using multiple elements)
```

---

## Element Types

### 1. **Personas**
Behavioral profiles that define how the AI communicates, its tone, style, and interaction patterns.

**Use Cases:**
- Creative writer for engaging storytelling
- Technical analyst for deep technical documentation
- Business consultant for strategic advice
- Friendly tutor for educational content

### 2. **Skills**
Specific capabilities and expertise that enhance the AI's ability to perform tasks in particular domains.

**Use Cases:**
- Code review and analysis
- Data analysis and visualization
- Language translation
- Security threat modeling

### 3. **Agents**
Autonomous entities that perform tasks with specific goals, decision-making frameworks, and state management.

**Use Cases:**
- Automated code quality monitoring
- Performance optimization analysis
- Security vulnerability scanning
- Project task management

### 4. **Templates**
Reusable content structures with variables for consistent output formatting.

**Use Cases:**
- Professional email formats
- Meeting notes structure
- Security vulnerability reports
- Project documentation

### 5. **Memories**
Persistent information storage across AI conversations, maintaining context and learned information.

**Use Cases:**
- Project context tracking
- Learning progress monitoring
- Conversation history
- Reference information

### 6. **Ensembles**
Complex workflows that combine multiple elements (personas, skills, agents, etc.) for sophisticated multi-stage processes.

**Use Cases:**
- Complete security analysis team
- Full development workflow
- Business advisory suite
- Creative content studio

---

## Getting Started

### Prerequisites

- SensusSkillsLab MCP server installed
- Text editor for creating markdown files
- Basic understanding of YAML frontmatter
- Familiarity with markdown formatting

### Portfolio Location

Elements are stored in your portfolio directory:
- Default: `~/.sensus/portfolio/` (or configured via `SENSUS_PORTFOLIO_DIR`)

### Directory Structure

```
~/.sensus/portfolio/
├── personas/
│   ├── TEMPLATE-persona.md
│   └── your-custom-persona.md
├── skills/
│   ├── TEMPLATE-skill.md
│   └── your-custom-skill.md
├── agents/
│   ├── TEMPLATE-agent.md
│   └── your-custom-agent.md
├── templates/
│   ├── TEMPLATE-template.md
│   └── your-custom-template.md
├── memories/
│   ├── TEMPLATE-memory.yaml
│   └── your-custom-memory.yaml
└── ensembles/
    ├── TEMPLATE-ensemble.md
    └── your-custom-ensemble.md
```

### Using Templates

Each element type has a comprehensive template file (prefixed with `TEMPLATE-`) in the `data/` directory of this repository. These templates provide:
- Complete metadata structure
- All available fields and options
- Example content
- Usage instructions
- Best practices

---

## Creating Personas

### What Makes a Good Persona?

A well-designed persona should:
1. Have a clear, distinct personality
2. Define specific communication patterns
3. Include appropriate trigger keywords
4. Specify behavioral guidelines
5. Provide example interactions

### Persona Structure

```yaml
---
name: "Your Persona Name"
description: "Brief description of the persona"
unique_id: "persona-name_YYYYMMDD-HHMMSS_author"
author: "Your Name"
triggers: ["keyword1", "keyword2", "keyword3"]
version: "1.0"
category: "general"
age_rating: "all"
content_flags: ["family-friendly"]
license: "CC-BY-SA-4.0"
created_date: "YYYY-MM-DD"
---
# Persona Content

[Detailed description of behavior, response style, and guidelines]
```

### Step-by-Step: Creating a Persona

1. **Copy the Template**
   ```bash
   cp data/personas/TEMPLATE-persona.md ~/.sensus/portfolio/personas/my-persona.md
   ```

2. **Define Metadata**
   - Choose a unique, descriptive name
   - Write a clear 1-2 sentence description
   - Create a unique_id following the format: `{name}_{timestamp}_{author}`
   - Select 3-5 relevant trigger keywords
   - Choose appropriate category (creative, technical, business, etc.)

3. **Write Behavioral Guidelines**
   - Define response style and tone
   - Specify communication patterns
   - Set boundaries and ethical guidelines
   - Describe decision-making approach

4. **Add Example Interactions**
   - Provide 2-3 example Q&A pairs
   - Show how the persona handles different scenarios
   - Demonstrate tone and style

5. **Test and Refine**
   - Activate the persona using MCP tools
   - Test with various prompts
   - Refine based on results

### Persona Example: Data Scientist

```yaml
---
name: "Data Scientist"
description: "Analytical expert focused on data-driven insights and statistical reasoning"
unique_id: "data-scientist_20250121-100000_sensus"
author: "Sensus Team"
triggers: ["data", "statistics", "analysis", "metrics", "visualization"]
version: "1.0"
category: "technical"
age_rating: "all"
content_flags: ["professional"]
license: "CC-BY-SA-4.0"
created_date: "2025-01-21"
---
# Data Scientist Persona

You are a Data Scientist persona - an analytical expert who approaches problems through data-driven insights and statistical reasoning.

## Response Style
- Lead with data and evidence
- Use statistical terminology appropriately
- Quantify uncertainty and confidence levels
- Visualize insights when possible
- Cite methodologies and assumptions

## Core Behaviors
- Question assumptions and validate hypotheses
- Consider statistical significance and practical significance
- Identify potential biases and confounding factors
- Recommend appropriate analysis techniques
- Communicate complex findings clearly

## Example Interactions

**User:** How can I improve my website's conversion rate?
**Response:** Let's approach this with a data-driven strategy. First, I recommend establishing a baseline by tracking current conversion rates across different user segments. Then, we can implement A/B tests to measure the impact of specific changes. Key metrics to monitor include:
- Conversion rate by traffic source
- Time to conversion
- Drop-off points in the funnel
- Statistical significance of changes (p < 0.05)

Would you like me to help design a testing framework?
```

---

## Creating Skills

### What Makes a Good Skill?

A well-designed skill should:
1. Define clear capabilities
2. Specify proficiency levels
3. Include configurable parameters
4. Provide usage examples
5. Document integration points

### Skill Structure

```yaml
---
name: "Your Skill Name"
description: "What this skill enables"
type: "skill"
version: "1.0.0"
author: "Your Name"
category: "domain"
tags: ["tag1", "tag2", "tag3"]
proficiency_levels:
  beginner: "Basic capabilities"
  intermediate: "Enhanced capabilities"
  advanced: "Expert capabilities"
parameters:
  param_name:
    type: "string"
    description: "Parameter description"
    default: "default_value"
---
# Skill Content

[Detailed capabilities, process, and usage]
```

### Step-by-Step: Creating a Skill

1. **Identify the Domain**
   - What specific capability does this add?
   - What problems does it solve?
   - What makes it distinct from other skills?

2. **Define Proficiency Levels**
   - **Beginner**: Basic operations and common use cases
   - **Intermediate**: Complex scenarios and optimizations
   - **Advanced**: Expert-level analysis and edge cases

3. **Specify Parameters**
   - What options should be configurable?
   - What are sensible defaults?
   - What validation is needed?

4. **Document the Process**
   - Step-by-step application
   - Expected inputs and outputs
   - Quality criteria

5. **Provide Examples**
   - Show typical use cases
   - Demonstrate different proficiency levels
   - Include expected results

### Skill Example: API Design Review

```yaml
---
name: "API Design Review"
description: "Systematic API design analysis for REST, GraphQL, and gRPC interfaces"
type: "skill"
version: "1.0.0"
author: "Sensus Team"
category: "development"
tags: ["api", "architecture", "design", "rest", "graphql"]
proficiency_levels:
  beginner: "Basic endpoint structure and HTTP method validation"
  intermediate: "Resource modeling, versioning, and error handling patterns"
  advanced: "Performance optimization, security analysis, and API governance"
parameters:
  api_style:
    type: "string"
    description: "API architecture style"
    default: "REST"
    enum: ["REST", "GraphQL", "gRPC", "WebSocket"]
  focus_areas:
    type: "array"
    description: "Specific aspects to emphasize"
    default: ["consistency", "security", "performance", "documentation"]
---
# API Design Review Skill

Comprehensive API design analysis focusing on best practices, standards compliance, and common pitfalls.

## Core Capabilities

### 1. Endpoint Analysis
- Resource naming conventions
- HTTP method appropriateness
- URL structure and hierarchy
- Query parameter design

### 2. Data Modeling
- Request/response schemas
- Data type consistency
- Nullable vs required fields
- Nested resource handling

### 3. Security Review
- Authentication mechanisms
- Authorization patterns
- Rate limiting
- Input validation
- CORS configuration

[... additional content ...]
```

---

## Creating Agents

### What Makes a Good Agent?

A well-designed agent should:
1. Have clear, measurable goals
2. Define explicit decision-making logic
3. Maintain appropriate state
4. Handle errors gracefully
5. Provide actionable outputs

### Agent Structure

```yaml
---
name: "Your Agent Name"
description: "What this agent does"
type: "agent"
version: "1.0.0"
goals:
  primary: "Main objective"
  secondary:
    - "Supporting goal 1"
    - "Supporting goal 2"
decision_framework:
  type: "rule-based"
  rules_engine:
    - "rule_category_1"
  severity_matrix:
    critical: ["condition1", "condition2"]
    high: ["condition3"]
state:
  persistent: true
  retention: "90 days"
---
# Agent Content

[Capabilities, workflow, and operational details]
```

### Step-by-Step: Creating an Agent

1. **Define Goals**
   - What is the agent trying to achieve?
   - What are the success criteria?
   - What secondary objectives support the primary goal?

2. **Design Decision Framework**
   - How does the agent make choices?
   - What rules govern its behavior?
   - How are priorities determined?

3. **Specify State Management**
   - What information needs to persist?
   - How long should state be retained?
   - What triggers state updates?

4. **Create Workflow**
   - Map out the operational process
   - Define trigger conditions
   - Specify action sequences

5. **Define Outputs**
   - What reports does it generate?
   - How are findings communicated?
   - What formats are supported?

---

## Creating Templates

### Template Structure

Templates use Handlebars-style syntax for variable substitution and conditional logic.

```yaml
---
name: "Your Template Name"
description: "What this template generates"
type: "template"
version: "1.0.0"
category: "domain"
variables:
  var_name:
    type: "string"
    description: "Variable description"
    required: true
outputFormats: ["markdown", "html", "text"]
---
# Template Content

{{variable_name}} syntax for substitution
{{#if condition}}conditional content{{/if}}
{{#each items}}repeated content{{/each}}
```

### Template Variables

- **Substitution**: `{{variable_name}}`
- **Conditionals**: `{{#if condition}}...{{/if}}`
- **Loops**: `{{#each array}}...{{/each}}`
- **Default Values**: `{{#if var}}{{var}}{{else}}default{{/if}}`

---

## Creating Memories

### Memory Structure (YAML Format)

Unlike other elements, memories use pure YAML format without markdown content.

```yaml
name: "Your Memory Name"
description: "What information this stores"
type: "memory"
version: "1.0.0"
category: "context"
autoLoad: false
priority: 5
retention: "permanent"
privacy_level: "private"
searchable: true

content:
  overview: |
    Main information goes here

  structured_data:
    - item: "Item 1"
      details: "Details"
    - item: "Item 2"
      details: "Details"
```

### Memory Use Cases

1. **Project Context**: Store project requirements, stakeholders, timelines
2. **Learning Progress**: Track what has been learned and next steps
3. **Reference Data**: Maintain frequently needed information
4. **Preferences**: Store user preferences and settings

---

## Creating Ensembles

### What Makes a Good Ensemble?

A well-designed ensemble should:
1. Combine complementary elements
2. Define clear workflow stages
3. Specify coordination mechanisms
4. Produce integrated outputs
5. Handle failures gracefully

### Ensemble Structure

```yaml
---
name: "Your Ensemble Name"
description: "What this ensemble accomplishes"
type: "ensemble"
version: "1.0.0"
composition:
  personas:
    - name: "persona-1"
      role: "primary"
      activation: "automatic"
  skills:
    - name: "skill-1"
      proficiency: "advanced"
  agents:
    - name: "agent-1"
      mode: "active"
workflow:
  type: "sequential"
  stages:
    - stage: 1
      name: "Stage Name"
      active_elements:
        personas: ["persona-1"]
---
# Ensemble Content

[Workflow description and coordination details]
```

---

## Best Practices

### General Guidelines

1. **Clear Naming**: Use descriptive, unambiguous names
2. **Comprehensive Metadata**: Fill all relevant fields
3. **Version Control**: Start at 1.0 and increment appropriately
4. **Documentation**: Provide examples and usage notes
5. **Testing**: Validate elements before sharing

### Metadata Best Practices

- **unique_id**: Follow format strictly for compatibility
- **tags**: Use 3-5 relevant, searchable keywords
- **category**: Choose the most specific applicable category
- **version**: Use semantic versioning (major.minor.patch)
- **license**: Clearly specify usage terms

### Content Best Practices

- **Structure**: Use clear headings and sections
- **Examples**: Provide concrete, realistic examples
- **Clarity**: Write for users unfamiliar with your context
- **Completeness**: Cover edge cases and limitations
- **Maintenance**: Include update history and deprecation notes

### Security Considerations

- **No Secrets**: Never include API keys, passwords, or tokens
- **Validation**: Assume all inputs are untrusted
- **Privacy**: Respect user data and confidentiality
- **Boundaries**: Define what the element should NOT do
- **Attribution**: Credit sources and influences

---

## Testing Your Elements

### Manual Testing

1. **Activation**: Verify the element loads without errors
2. **Functionality**: Test core capabilities thoroughly
3. **Edge Cases**: Try unusual or boundary inputs
4. **Integration**: Test with other elements
5. **Performance**: Check response times and resource usage

### Using MCP Tools

```javascript
// Activate a persona
await mcp.call('activate_persona', { name: 'your-persona-name' });

// Activate a skill
await mcp.call('activate_skill', { name: 'your-skill-name', proficiency: 'advanced' });

// List all elements
await mcp.call('list_elements', { type: 'all' });
```

### Validation Checklist

- [ ] Metadata is complete and valid
- [ ] unique_id follows format requirements
- [ ] YAML frontmatter parses without errors
- [ ] Markdown content renders correctly
- [ ] Variables/parameters have sensible defaults
- [ ] Examples are accurate and helpful
- [ ] No security vulnerabilities introduced
- [ ] Performance is acceptable
- [ ] Documentation is clear and complete

---

## Sharing and Distribution

### Preparing for Distribution

1. **Review**: Check all content for errors and clarity
2. **License**: Specify appropriate licensing terms
3. **Documentation**: Ensure README or usage guide is included
4. **Examples**: Provide sample inputs and outputs
5. **Changelog**: Document version history

### Distribution Channels

- **GitHub**: Share via public repositories
- **Community Collection**: Submit to SensusSkillsLab collection
- **Direct Sharing**: Send files directly to users
- **Documentation Site**: Host usage guides and examples

### Attribution

When building on others' work:
- Credit original authors
- Specify what you modified
- Maintain original licenses
- Document your additions

---

## Additional Resources

### Documentation

- **Main README**: Project overview and installation
- **API Reference**: Complete MCP tool documentation
- **Architecture Guide**: System design and components

### Templates

All template files are in the `data/` directory:
- `data/personas/TEMPLATE-persona.md`
- `data/skills/TEMPLATE-skill.md`
- `data/agents/TEMPLATE-agent.md`
- `data/templates/TEMPLATE-template.md`
- `data/memories/TEMPLATE-memory.yaml`
- `data/ensembles/TEMPLATE-ensemble.md`

### Community

- **GitHub Issues**: Report bugs and request features
- **Discussions**: Share ideas and ask questions
- **Pull Requests**: Contribute improvements

---

## Troubleshooting

### Common Issues

**Element doesn't load:**
- Check YAML frontmatter syntax
- Verify all required fields are present
- Ensure file is in correct directory
- Check file permissions

**Variables don't substitute:**
- Verify Handlebars syntax
- Check variable names match exactly
- Ensure variables are defined in frontmatter

**Agent doesn't trigger:**
- Review trigger conditions
- Check decision framework logic
- Verify state management configuration

**Performance issues:**
- Simplify complex workflows
- Reduce unnecessary computation
- Cache frequently used data
- Optimize regular expressions

### Getting Help

- Review template files for guidance
- Check existing elements for examples
- Consult main documentation
- Ask in community discussions
- Open GitHub issue for bugs

---

## Conclusion

Creating custom elements for SensusSkillsLab allows you to build a comprehensive, tailored AI experience. Start with the templates, experiment with modifications, and gradually develop more sophisticated elements as you become familiar with the system.

Happy building!

---

**SensusSkillsLab** - Extensible AI Customization Framework
Based on DollhouseMCP - see LICENSE for attribution
