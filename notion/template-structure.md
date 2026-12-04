# AI Prompt Library - Notion Template Structure

## Database: Prompts
**Properties:**
- Name (Title)
- Category (Select): Content, Business, Coding, Learning, Productivity, Marketing, Creative, Analysis
- Subcategory (Select)
- Difficulty (Select): Beginner, Intermediate, Advanced
- Model Compatibility (Multi-select): ChatGPT, Claude, Gemini, Llama, Local
- Tags (Multi-select)
- Status (Select): Draft, Tested, Approved, Archived
- Use Case (Text)
- Variables (Text) - List of {{placeholders}}
- Prompt Body (Long Text)
- Example Output (Long Text)
- Notes (Long Text)
- Date Added (Date)
- Last Updated (Date)
- Times Used (Number)
- Rating (Number 1-5)

## Database: Prompt Chains
**Properties:**
- Name (Title)
- Description (Text)
- Steps (Number)
- Prompts (Relation → Prompts)
- Input Template (Long Text)
- Output Template (Long Text)
- Status (Select)

## Database: Categories
**Properties:**
- Name (Title)
- Description (Text)
- Icon (Text)
- Color (Select)
- Order (Number)

## Views

### All Prompts (Table)
- Group by Category
- Sort by Rating desc, Times Used desc
- Filter: Status = Approved

### By Category (Board)
- Group by Category
- Cards show: Name, Difficulty, Rating
- Drag to reorder

### My Favorites (List)
- Filter: Rating >= 4 AND Times Used > 0
- Sort by Last Updated desc

### Need Testing (Table)
- Filter: Status = Tested
- Sort by Date Added

## Pages

### 🏠 Dashboard
- Quick capture form (inline)
- Stats: Total prompts, By category, Avg rating, Most used
- Recent additions
- Quick links to category views

### 📚 Category Pages (8)
Each category page has:
- Category description + best practices
- Linked database view (filtered)
- Subcategory tabs
- "Add new prompt" button

### ⚡ Quick Reference
- One-page cheat sheet
- Most used prompts (top 10)
- Prompt patterns (role, context, constraints, format)
- Variable dictionary
- Model-specific tips

### 🔗 Prompt Chains
- Visual flowchart (Mermaid)
- Step-by-step execution guide
- Test cases

### 📝 Testing Lab
- Prompt testing template
- A/B comparison table
- Model comparison matrix
- Feedback collection form

### 📖 Guide (Embedded)
- Link to PDF guide
- Video walkthroughs (placeholder)
- FAQ

## Templates

### New Prompt Template
```
Name: 
Category: [Select]
Subcategory: [Select]
Difficulty: [Select]
Model Compatibility: [Multi-select]
Variables: {{var1}}, {{var2}}, ...
Prompt Body:
```
[PASTE PROMPT HERE]
```

Example Output:
```
[PASTE EXAMPLE]
```

Use Case:
```
[DESCRIBE WHEN TO USE]
```

Notes:
```
[ANY ADDITIONAL CONTEXT]
```

### Prompt Chain Template
```
Name:
Description:
Input Template:
Step 1: [Prompt Name] → Output feeds to Step 2
Step 2: [Prompt Name] → Output feeds to Step 3
...
Final Output Template:
```

## Automation Ideas (via Notion API + Make/n8n)

1. **Auto-tagging**: Classify new prompts by content
2. **Usage tracking**: Increment "Times Used" when copied
3. **Weekly digest**: Email top 5 prompts by category
4. **Model testing**: Batch run prompts across models, compare
5. **Backup**: Daily export to GitHub/GDrive
6. **Sharing**: Generate public link for specific prompts

## Setup Instructions

1. Duplicate this template to your Notion workspace
2. Create the databases (copy structure above)
3. Set up views as described
4. Import prompts from `master-prompt-library.md`
5. Customize categories/tags for your workflow
6. Share with team (if applicable)
7. Set up automations (optional)

## Import Process

For each prompt in the master library:
1. Create new page in Prompts database
2. Fill properties from the structured format
3. Paste prompt body → Prompt Body property
4. Extract variables → Variables property
5. Set category/subcategory/difficulty
4. Add example output if available
5. Set Status = "Approved" after testing

---

*This template is part of the AI Prompt Templates & Guides product*
*Compatible with: Notion Free Plan (personal) / Team Plan (shared)*