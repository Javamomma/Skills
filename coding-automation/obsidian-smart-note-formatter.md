---
name: obsidian-smart-note-formatter
description: "Formats raw content into Obsidian-ready notes with YAML frontmatter, tags, and bi-directional links. Use when: (1) User provides web clippings, PDF summaries, or raw text to format for Obsidian, (2) User mentions Obsidian vault, note formatting, or knowledge management, (3) User requests 'format this for Obsidian' or 'create an Obsidian note', (4) Working with research materials that need structured formatting, (5) Converting content with specific YAML frontmatter, tags, or wikilink requirements."
---

# Obsidian Smart Note Formatter

## Overview

Transforms raw web clippings, PDF summaries, or unstructured text into properly formatted Obsidian notes with custom YAML frontmatter, relevant tags, and bi-directional wikilinks.

## Workflow

### 1. Receive Raw Content
User provides:
- Web article text or URL
- PDF summary/highlights
- Meeting notes
- Research snippets
- Book excerpts
- Any unstructured text

### 2. Analyze Content for Structure
Identify:
- **Main topic**: What is this note about?
- **Note type**: Literature note, permanent note, fleeting note, MOC (Map of Content)
- **Key concepts**: Ideas that deserve their own notes or links
- **Related topics**: Existing notes this should link to
- **Metadata**: Author, source, date, tags

### 3. Generate YAML Frontmatter

Apply user's custom frontmatter template or use standard structure:

```yaml
---
title: "{{Main Topic}}"
date: {{YYYY-MM-DD}}
type: {{literature/permanent/fleeting/moc}}
tags:
  - {{topic-tag}}
  - {{category-tag}}
  - {{source-type}}
source: "{{URL or citation}}"
author: "{{Author name}}"
created: {{YYYY-MM-DD HH:mm}}
modified: {{YYYY-MM-DD HH:mm}}
status: {{draft/review/complete}}
---
```

**Common frontmatter variations**:

#### Legal Research Note
```yaml
---
title: "Case Brief: Brown v. Board of Education"
date: 2024-12-03
type: legal-brief
tags:
  - constitutional-law
  - education
  - civil-rights
case: Brown v. Board of Educ., 347 U.S. 483 (1954)
court: Supreme Court
year: 1954
status: complete
---
```

#### Article/Paper Note
```yaml
---
title: "Extractive Metallurgy of Copper Concentrates"
date: 2024-12-03
type: literature
tags:
  - metallurgy
  - copper
  - mining-engineering
source: "https://example.com/article"
author: "Smith, John"
publication: "Mining Engineering Journal"
year: 2023
status: review
---
```

#### Meeting Note
```yaml
---
title: "Project Kickoff - Q4 2024"
date: 2024-12-03
type: meeting
tags:
  - meetings
  - project-alpha
  - team-sync
attendees:
  - Alice
  - Bob
  - Charlie
status: complete
---
```

### 4. Add Bi-Directional Links [[]]

Convert key concepts to wikilinks:

**Before**:
```
The Supreme Court held that separate educational facilities are inherently unequal,
violating the Equal Protection Clause of the Fourteenth Amendment.
```

**After**:
```
The [[Supreme Court]] held that separate educational facilities are inherently unequal,
violating the [[Equal Protection Clause]] of the [[Fourteenth Amendment]].
```

**Linking strategy**:
- Link **concepts**, not common words
- Link to existing notes when known
- Create links to notes that should exist (will appear as unlinked references)
- Use aliases for variations: `[[Equal Protection Clause|equal protection]]`

### 5. Apply Consistent Tagging

**Tag hierarchy**:
```
#topic/subtopic/specific

Examples:
#law/environmental/nepa
#mining/methods/underground
#economics/markets/commodities
```

**Common tag categories**:
- Subject domain: `#law`, `#mining`, `#coding`
- Source type: `#article`, `#book`, `#video`, `#podcast`
- Status: `#todo`, `#in-progress`, `#complete`
- Projects: `#project/alpha`
- Context: `#work`, `#personal`, `#research`

### 6. Format Content Body

Structure note content:

```markdown
# {{Title}}

## Summary
[1-3 sentence summary of main idea]

## Key Points
- [[Concept 1]]: Brief explanation
- [[Concept 2]]: Brief explanation
- [[Concept 3]]: Brief explanation

## Detailed Notes
[Main content with wikilinks and formatting]

## Related Notes
- [[Related Note 1]]
- [[Related Note 2]]
- [[MOC - Main Topic]]

## Questions/Follow-Up
- [ ] Question to explore further
- [ ] Topic to research

## References
[Source citations, links, bibliography]
```

## Template Library

### Literature Note Template
```markdown
---
title: "{{Article Title}}"
date: {{date}}
type: literature
tags: [{{tags}}]
source: "{{URL}}"
author: "{{author}}"
---

# {{Article Title}}

## Summary
{{1-3 sentence summary}}

## Key Concepts
- [[Concept]]: {{definition or explanation}}

## Notes
{{Main content with links}}

## My Thoughts
{{Personal insights, connections to other ideas}}

## Related
- [[Related Note]]

## Citations
{{Bibliographic info}}
```

### Fleeting Note Template
```markdown
---
date: {{date}}
type: fleeting
tags: [fleeting, {{topic}}]
---

# Quick Note: {{topic}}

{{Raw idea or observation}}

**Process into**: [[Permanent Note - {{Topic}}]]
```

### Permanent Note Template
```markdown
---
title: "{{Concept Name}}"
date: {{date}}
type: permanent
tags: [{{main-topic}}, {{secondary-topics}}]
---

# {{Concept Name}}

## Definition
{{Clear, concise definition in own words}}

## Why It Matters
{{Importance and applications}}

## How It Works
{{Explanation with examples}}

## Connections
- Related to: [[Concept A]] because {{reason}}
- Contrasts with: [[Concept B]] in that {{difference}}
- Part of: [[Larger Framework]]

## Examples
{{Real-world examples}}

## Sources
- [[Literature Note 1]]
- [[Literature Note 2]]
```

## User Customization

### Request User's Template (First Use)
```
To format notes optimally for your vault, please provide:
1. Your standard YAML frontmatter fields
2. Your tagging convention (hierarchical? flat?)
3. Common note types you use
4. Any naming conventions for notes

Or I can use the standard Zettelkasten format shown above.
```

### Store User Preferences
If user provides template, apply consistently:
```markdown
User's Custom Frontmatter:
- Includes: category, priority, related-projects
- Uses: #flat-tags (not hierarchical)
- Note titles: "YYYYMMDD - Title" format
```

## Special Handling

### Web Clippings
- Extract article title, author, publication date
- Remove ads, navigation, footers
- Preserve important formatting (headings, lists, code blocks)
- Add source URL to frontmatter and bottom of note

### PDF Highlights
- Group highlights by section/chapter
- Preserve page numbers for citations
- Link related highlights

### Code Snippets
```markdown
## Code: {{Purpose}}

Language: {{lang}}
Source: [[Project Name]]

​```{{lang}}
{{code}}
​```

**Usage**: {{when/why to use}}
**Related**: [[Concept]], [[Pattern]]
```

### Legal Citations
```markdown
## Case: Brown v. Board of Education

**Citation**: [[Brown v. Board of Educ.]], 347 U.S. 483 (1954)
**Court**: [[Supreme Court]]
**Issue**: [[Equal Protection Clause]] in education
**Holding**: [[Separate but equal]] doctrine unconstitutional in public education

**Key Quote**:
> "Separate educational facilities are inherently unequal."

**Related Cases**:
- Overruled: [[Plessy v. Ferguson]]
- Applied in: [[Green v. County School Board]]
```

## Output Format

```markdown
# Formatted Obsidian Note

[Complete note with frontmatter, links, tags, and structured content]

---

## Formatting Notes
- Created {{number}} wikilinks to: {{list key linked concepts}}
- Suggested tags: {{tags used}}
- Note type: {{type}}
- Recommended location: {{folder suggestion if applicable}}

## Suggested Follow-Up Notes
- [ ] Create permanent note on [[Concept X]]
- [ ] Link to existing [[MOC - Topic]]
- [ ] Add to [[Daily Note - {{date}}]]
```

## Quality Checks

Before outputting:
- [ ] YAML frontmatter is valid (no syntax errors)
- [ ] All wikilinks use [[double brackets]]
- [ ] Tags follow user's convention or standard format
- [ ] Title is clear and searchable
- [ ] Key concepts are linked
- [ ] Source attribution is complete
- [ ] Content is organized with headers
- [ ] No orphaned notes (suggest at least one link to existing note)

Focus on creating atomic notes (one main idea per note) with rich connections to enable emergence of insights through linking.
