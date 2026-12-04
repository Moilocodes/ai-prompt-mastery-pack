# Notion Template — Import Instructions

**Product:** AI Prompt Mastery Pack
**Template:** Prompt Library System

---

## Quick Start (5 Minutes)

### Option A: Duplicate Published Template (Recommended)
1. Open the template link: `[TEMPLATE_URL_TO_BE_PROVIDED]`
2. Click **"Duplicate"** in top-right corner
3. Select your workspace
4. Done! All databases, views, and templates are ready.

### Option B: Manual Setup (If link unavailable)
Follow steps below to recreate from scratch.

---

## Manual Setup Instructions

### Step 1: Create Databases

Create **3 databases** in your Notion workspace:

#### 1️⃣ Database: "Prompts"
**Properties:**
| Property | Type | Options/Config |
|----------|------|----------------|
| Name | Title | — |
| Category | Select | Content, Business, Coding, Learning, Productivity, Marketing, Creative, Analysis |
| Subcategory | Select | (Add as needed per category) |
| Difficulty | Select | Beginner, Intermediate, Advanced |
| Model Compatibility | Multi-select | ChatGPT, Claude, Gemini, Llama, Local |
| Tags | Multi-select | (e.g., few-shot, chain-of-thought, json-output) |
| Status | Select | Draft, Tested, Approved, Archived |
| Use Case | Text | — |
| Variables | Text | List {{placeholders}} (e.g., {{topic}}, {{audience}}) |
| Prompt Body | Long Text | — |
| Example Output | Long Text | — |
| Notes | Long Text | — |
| Date Added | Date | — |
| Last Updated | Date | — |
| Times Used | Number | — |
| Rating | Number | 1-5 (format as number) |

#### 2️⃣ Database: "Prompt Chains"
**Properties:**
| Property | Type | Options/Config |
|----------|------|----------------|
| Name | Title | — |
| Description | Text | — |
| Steps | Number | — |
| Prompts | Relation | → Prompts (link multiple) |
| Input Template | Long Text | — |
| Output Template | Long Text | — |
| Status | Select | Draft, Active, Archived |

#### 3️⃣ Database: "Categories"
**Properties:**
| Property | Type | Options/Config |
|----------|------|----------------|
| Name | Title | — |
| Description | Text | — |
| Icon | Text | Emoji (e.g., ✍️, 💼, 💻) |
| Color | Select | Red, Orange, Yellow, Green, Blue, Purple, Pink, Gray |
| Order | Number | For custom sorting |

---

### Step 2: Create Views

#### In "Prompts" Database:

**View 1: "All Prompts" (Table)**
- Group by: Category
- Sort: Rating (desc), Times Used (desc)
- Filter: Status = Approved
- Show properties: Name, Category, Difficulty, Rating, Status

**View 2: "By Category" (Board)**
- Group by: Category
- Card preview: Name, Difficulty, Rating
- Allow drag-to-reorder

**View 3: "My Favorites" (List)**
- Filter: Rating ≥ 4 AND Times Used > 0
- Sort: Last Updated (desc)

**View 4: "Need Testing" (Table)**
- Filter: Status = Tested
- Sort: Date Added (asc)

#### In "Prompt Chains" Database:
- Default Table view with all properties
- Filter: Status = Active

#### In "Categories" Database:
- Table view sorted by Order

---

### Step 3: Create Pages

Create these pages at the top level of your workspace:

#### 🏠 Dashboard
- **Quick Capture Form** (inline): Linked database view of Prompts with minimal fields
- **Stats Section** (callout blocks):
  - Total Prompts: `=count(prop("Name"))`
  - By Category: Grouped count
  - Avg Rating: `=round(average(prop("Rating")), 1)`
  - Most Used: `=max(prop("Times Used"))`
- **Recent Additions**: Linked database view (Prompts, sort by Date Added desc, limit 5)
- **Quick Links**: Buttons to each Category page

#### 📚 Category Pages (8 total)
For each category (Content, Business, Coding, Learning, Productivity, Marketing, Creative, Analysis):

1. Create page named "📝 Content Creation" (use Category icon)
2. Add description + best practices (from guide)
3. Add **Linked Database** → Prompts → Filter: Category = [this category]
4. Add **Subcategory Tabs** (toggle headings for each subcategory)
5. Add "➕ Add New Prompt" button (template button)

#### ⚡ Quick Reference
- One-page cheat sheet with:
  - Most used prompts (Top 10 by Times Used)
  - Prompt patterns (Role, Context, Constraints, Format)
  - Variable dictionary
  - Model-specific tips table

#### 🔗 Prompt Chains
- Visual flowchart (Mermaid code block)
- Step-by-step execution guide
- Test cases table

#### 📝 Testing Lab
- Prompt testing template (inline database)
- A/B comparison table
- Model comparison matrix
- Feedback collection form

#### 📖 Guide
- Embed PDF guide (when available)
- Link to video walkthroughs (placeholder)
- FAQ toggle list

---

### Step 4: Add Templates

#### In "Prompts" Database → New Template → "New Prompt"

**Template Content:**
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

#### In "Prompt Chains" Database → New Template → "New Chain"

```
Name:
Description:
Input Template:
Step 1: [Prompt Name] → Output feeds to Step 2
Step 2: [Prompt Name] → Output feeds to Step 3
...
Final Output Template:
```

---

### Step 5: Import Prompts

**From `master-prompt-library.md`:**

For each prompt in the master library:
1. Click "➕ New" in Prompts database → Select "New Prompt" template
2. Fill properties from the structured format
3. Paste prompt body → Prompt Body property
4. Extract variables ({{topic}}, {{audience}}, etc.) → Variables property
5. Set Category, Subcategory, Difficulty
6. Add Example Output if available in guide
7. Set Status = "Approved" after testing

**Estimated time:** 30-45 minutes for all 50+ prompts

---

### Step 6: Set Up Automations (Optional)

**Via Make (make.com) or n8n:**

1. **Auto-tagging**: When new prompt created → Classify by content → Set Tags
2. **Usage tracking**: When prompt copied (button click) → Increment "Times Used"
3. **Weekly digest**: Every Monday → Email top 5 prompts by category
4. **Model testing**: Monthly → Batch run prompts across models → Compare outputs
5. **Backup**: Daily → Export all databases → Save to GitHub/GDrive
6. **Sharing**: Generate public link for specific prompts

**Webhook URLs needed:** Notion API integration token + database IDs

---

## Verification Checklist

After setup, verify:

- [ ] All 3 databases created with correct properties
- [ ] All 4 views in Prompts database working
- [ ] 8 Category pages linked and filtered correctly
- [ ] Dashboard stats calculating correctly
- [ ] Templates create new entries with all fields
- [ ] At least 5 prompts imported and tagged "Approved"
- [ ] Quick Reference page shows data
- [ ] Mobile view works (test on phone)

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Relation not showing | Check both databases have Relation property pointing to each other |
| Formula errors | Ensure property names match exactly (case-sensitive) |
| Views not filtering | Verify Select options match exactly (including capitalization) |
| Template not appearing | Check "New Template" button in database → Templates section |
| Slow performance | Archive old prompts (Status = Archived), limit linked database views |

---

## Support

- **Documentation:** This guide + `template-structure.md` + `master-prompt-library.md`
- **Video walkthrough:** [To be added]
- **Email:** [support email]

---

*Template Version 1.0 | Compatible with Notion Free Plan (personal) / Team Plan (shared)*