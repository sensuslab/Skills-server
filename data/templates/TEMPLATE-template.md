---
# TEMPLATE TEMPLATE
# Copy this file and customize it to create your own content template
# Templates provide reusable formats for consistent content generation

name: "Your Template Name"
description: "A clear description of what this template generates"
type: "template"
version: "1.0.0"
author: "Your Name or Organization"
created: "YYYY-MM-DD"
category: "general"  # Options: communication, documentation, reports, creative, technical, etc.
tags: ["tag1", "tag2", "tag3", "template"]

# Variables define customizable fields in the template
variables:
  variable_name:
    type: "string"  # string, number, boolean, array, object
    description: "What this variable represents"
    required: true  # Whether this must be provided
    default: "default_value"  # Optional default

  recipient_name:
    type: "string"
    description: "Name of the recipient"
    required: true

  date:
    type: "string"
    description: "Date for the document"
    required: false
    default: "{{current_date}}"

  tone:
    type: "string"
    description: "Overall tone of the content"
    default: "professional"
    enum: ["formal", "professional", "casual", "friendly"]

  detail_level:
    type: "string"
    description: "Level of detail to include"
    default: "standard"
    enum: ["brief", "standard", "detailed", "comprehensive"]

# Output formats this template supports
outputFormats: ["text", "markdown", "html"]

# Other templates this one can include
includes: []
---
# {{name}}

{{#if title}}## {{title}}{{/if}}

**Date**: {{date}}
{{#if reference_number}}**Reference**: {{reference_number}}{{/if}}
{{#if recipient_name}}**To**: {{recipient_name}}{{/if}}
{{#if sender_name}}**From**: {{sender_name}}{{/if}}

---

## Introduction

{{#if custom_intro}}
{{custom_intro}}
{{else}}
[Default introduction text goes here. Provide context and purpose of this document.]
{{/if}}

## Main Content

{{#if detail_level == 'brief'}}
[Brief version of content - key points only]

### Key Points:
{{#if key_points}}
{{#each key_points}}
- {{this}}
{{/each}}
{{else}}
- [Point 1]
- [Point 2]
- [Point 3]
{{/if}}

{{else if detail_level == 'comprehensive'}}
[Comprehensive version with full details]

### Section 1: [Section Title]
{{#if section_1_content}}
{{section_1_content}}
{{else}}
[Detailed content for section 1]
{{/if}}

### Section 2: [Section Title]
{{#if section_2_content}}
{{section_2_content}}
{{else}}
[Detailed content for section 2]
{{/if}}

### Section 3: [Section Title]
{{#if section_3_content}}
{{section_3_content}}
{{else}}
[Detailed content for section 3]
{{/if}}

{{else}}
[Standard detail level]

### Overview
{{#if overview}}
{{overview}}
{{else}}
[Standard overview content]
{{/if}}

### Details
{{#if details}}
{{details}}
{{else}}
[Standard details content]
{{/if}}
{{/if}}

{{#if include_examples}}
## Examples

### Example 1: [Example Title]
[Example content]

### Example 2: [Example Title]
[Example content]
{{/if}}

{{#if action_items}}
## Action Items

{{#each action_items}}
{{@index}}. {{item}}{{#if deadline}} - Due: {{deadline}}{{/if}}
{{/each}}
{{/if}}

{{#if include_timeline}}
## Timeline

| Phase | Activities | Duration |
|-------|-----------|----------|
| {{#each timeline_phases}}
| {{phase}} | {{activities}} | {{duration}} |
{{/each}}
{{/if}}

{{#if attachments}}
## Attachments

{{#each attachments}}
- {{name}}{{#if description}} - {{description}}{{/if}}
{{/each}}
{{/if}}

## Conclusion

{{#if custom_conclusion}}
{{custom_conclusion}}
{{else}}
[Default conclusion text. Summarize key points and next steps.]
{{/if}}

{{#if call_to_action}}
### Next Steps
{{call_to_action}}
{{/if}}

---

{{#if include_signature}}
{{#if tone == 'formal'}}
Respectfully submitted,
{{else if tone == 'professional'}}
Best regards,
{{else if tone == 'friendly'}}
Kind regards,
{{else}}
Cheers,
{{/if}}

{{#if sender_name}}
{{sender_name}}
{{#if sender_title}}{{sender_title}}{{/if}}
{{#if organization}}{{organization}}{{/if}}
{{/if}}
{{/if}}

{{#if footer_note}}
---
*{{footer_note}}*
{{/if}}

{{#if confidentiality_notice}}
---
**CONFIDENTIALITY NOTICE**: [Your confidentiality notice text here]
{{/if}}

---

## Template Usage Instructions

### Required Variables
- `{{required_var_1}}`: [Description]
- `{{required_var_2}}`: [Description]

### Optional Variables
- `{{optional_var_1}}`: [Description] (Default: [value])
- `{{optional_var_2}}`: [Description] (Default: [value])

### Conditional Sections
The following sections are included based on variables:
- Set `include_examples: true` to add examples section
- Set `include_timeline: true` to add timeline table
- Provide `action_items` array to include action items
- Provide `attachments` array to list attachments

### Output Formats
This template supports: {{#each outputFormats}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}

### Tone Options
Available tones: {{#each variables.tone.enum}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}
