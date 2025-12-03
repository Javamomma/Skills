---
name: steel-composition-analyzer
description: "Analyzes knife steel compositions and provides performance ratings. Use when: (1) User provides knife steel name or composition (e.g., CPM MagnaCut, S30V, VG-10), (2) Comparing knife steels for purchasing decisions, (3) User asks about steel properties (toughness, edge retention, corrosion resistance), (4) Knife collecting, sharpening, or maintenance questions, (5) User mentions specific steel chemistry or alloying elements."
---

# Steel Composition Analyzer

## Overview

Analyzes knife steel chemical compositions to rate performance on toughness, edge retention, and corrosion resistance based on metallurgy principles.

## Workflow

### 1. Identify Steel

Receive steel name or composition. Common formats:
- Brand name: "CPM MagnaCut", "S30V", "VG-10"
- Composition: "1.15% C, 14% Cr, 4% V, 2% Mo"
- Category: "High-carbon stainless", "Tool steel", "Powder metallurgy"

### 2. Retrieve/Display Composition

```markdown
## Steel: {{Name}}

**Category**: {{Stainless / Carbon / Tool / PM}}
**Manufacturer**: {{Crucible, Böhler, Hitachi, etc.}}

**Chemical Composition**:
- Carbon (C): {{X.XX}}%
- Chromium (Cr): {{X.XX}}%
- Vanadium (V): {{X.XX}}%
- Molybdenum (Mo): {{X.XX}}%
- Tungsten (W): {{X.XX}}%
- [Other elements as applicable]
```

### 3. Analyze Performance Characteristics

Rate on 0-10 scale based on composition:

```markdown
## Performance Ratings

### Edge Retention: {{X}}/10
[How long the edge stays sharp]

**Analysis**:
{{Based on carbon content and carbide-forming elements}}
{{Explain what drives this rating}}

### Toughness: {{X}}/10
[Resistance to chipping and breaking]

**Analysis**:
{{Based on grain structure and carbon/alloy balance}}
{{Explain trade-offs}}

### Corrosion Resistance: {{X}}/10
[Rust and stain resistance]

**Analysis**:
{{Based on chromium content and carbide distribution}}
{{Practical implications}}

### Ease of Sharpening: {{X}}/10
[How difficult to sharpen]

**Analysis**:
{{Inverse relationship with edge retention}}
{{What abrasives needed}}
```

### 4. Provide Context and Comparisons

```markdown
## Performance Context

**Best use cases**:
- {{Application 1}}
- {{Application 2}}

**Not ideal for**:
- {{Limitation 1}}
- {{Limitation 2}}

**Similar steels**:
- {{Steel 1}}: {{Brief comparison}}
- {{Steel 2}}: {{Brief comparison}}

**The trade-off triangle**:
```
        Edge Retention
              /\
             /  \
            /    \
           /      \
    Toughness ---- Corrosion Resistance

{{Explanation of where this steel sits}}
```

## Rating System Explained

### Edge Retention (How Long It Stays Sharp)

**Primary drivers**:
- **Carbon content** (higher = harder = longer edge)
  - <0.6% C: Poor (soft, won't hold edge)
  - 0.6-1.0% C: Good (standard knife steel)
  - 1.0-1.5% C: Excellent (hard, long-lasting edge)
  - >1.5% C: Exceptional (but brittle)

- **Carbide-forming elements** (form hard particles that resist wear)
  - Vanadium (V): Forms very hard vanadium carbides
  - Tungsten (W): Forms hard tungsten carbides
  - Molybdenum (Mo): Moderate hardness carbides

**Rating scale**:
- 2-3/10: Soft stainless (420HC, AUS-6) - needs frequent sharpening
- 4-5/10: Standard stainless (AUS-8, 8Cr13MoV) - decent for EDC
- 6-7/10: Premium stainless (S30V, VG-10) - excellent edge retention
- 8-9/10: Super steels (M390, S90V) - exceptionally long edge life
- 10/10: Extreme (S125V, Rex 121) - rarely needs sharpening

### Toughness (Resistance to Chipping/Breaking)

**Primary drivers**:
- **Grain structure** (finer = tougher)
  - Powder metallurgy (PM) steels: Very fine, uniform grain
  - Conventional steels: Coarser grain, less tough

- **Carbon/carbide balance**
  - Lower carbon: Tougher (less hard carbide, more ductile matrix)
  - Higher vanadium: Less tough (large vanadium carbides are brittle)

- **Heat treatment**
  - Lower hardness (58 HRC): Tougher
  - Higher hardness (62 HRC): More brittle

**Rating scale**:
- 2-3/10: Brittle (S125V, ZDP-189) - chips easily on hard use
- 4-5/10: Moderate (S30V, M390) - fine for careful use
- 6-7/10: Tough (CPM-3V, 14C28N) - good for hard use
- 8-9/10: Very tough (CPM-4V, Cruwear) - batoning, prying
- 10/10: Extreme (3V, Infi) - can abuse heavily

### Corrosion Resistance (Rust/Staining)

**Primary driver**:
- **Chromium in solution** (not tied up in carbides)
  - <10.5% Cr: Not stainless (will rust easily)
  - 10.5-13% Cr: Stainless (resists rust in normal use)
  - 13-16% Cr: High stainless (very rust-resistant)
  - >16% Cr: Exceptional (H1, LC200N) - saltwater-proof

**Caveat**: Total chromium ≠ effective chromium
- If high carbon/vanadium, chromium tied up in carbides
- Example: M390 has 20% Cr but only ~14% in solution (rest in carbides)

**Rating scale**:
- 1-2/10: Carbon steel (1095, O1) - rusts overnight if wet
- 3-4/10: Low stainless (420, AUS-6) - stains easily
- 5-6/10: Standard stainless (8Cr13MoV, AUS-8) - resists normal moisture
- 7-8/10: High stainless (S30V, VG-10) - very corrosion-resistant
- 9-10/10: Extreme (H1, LC200N, MagnaCut) - saltwater, humid climates

### Ease of Sharpening

**Primary drivers**:
- **Carbide volume and hardness** (more/harder = harder to sharpen)
- **Overall hardness** (higher HRC = harder to sharpen)

**Rating scale**:
- 2-3/10: Very difficult (S90V, S125V) - requires diamond stones, very slow
- 4-5/10: Difficult (M390, ZDP-189) - diamond or CBN recommended
- 6-7/10: Moderate (S30V, 20CV) - standard stones work, takes time
- 8-9/10: Easy (VG-10, 14C28N) - sharpens quickly on ceramic/stone
- 10/10: Very easy (420HC, AUS-8) - sharpens in minutes

## Example Steel Analyses

### Example 1: CPM MagnaCut

```markdown
## Steel: CPM MagnaCut

**Category**: Powder Metallurgy Stainless
**Manufacturer**: Crucible Industries (USA)

**Chemical Composition**:
- Carbon (C): 1.15%
- Chromium (Cr): 10.7%
- Vanadium (V): 4.0%
- Molybdenum (Mo): 2.0%
- Niobium (Nb): 0.3%
- Nitrogen (N): 0.4%

---

## Performance Ratings

### Edge Retention: 8/10

**Analysis**:
High carbon (1.15%) and significant vanadium (4%) form hard vanadium carbides
that resist wear extremely well. Comparable to M390 in edge retention tests.
The PM process ensures uniform carbide distribution, maximizing wear resistance.

### Toughness: 8/10

**Analysis**:
Despite high carbide content, MagnaCut achieves exceptional toughness for a
stainless steel. PM processing creates fine, uniform carbides that don't act
as stress concentrators like large carbides in conventional steels. Toughness
~4× better than S30V. Equivalent to many carbon/tool steels while being stainless.

**Why so tough?**
- Nitrogen addition refines carbides
- Niobium forms tiny MC carbides (extremely fine)
- PM process prevents large carbide clusters

### Corrosion Resistance: 9/10

**Analysis**:
Despite "only" 10.7% total chromium (typical stainless is 13%+), MagnaCut has
exceptional corrosion resistance because nearly ALL chromium remains in solution
(not tied up in carbides). Nitrogen addition forms nitrides instead of chromium
carbides, leaving chromium available for rust protection.

**Practical result**: Comparable to 14-16% chromium stainless steels. Passes
saltwater testing. Can be used in marine environments.

### Ease of Sharpening: 6/10

**Analysis**:
Moderate difficulty due to high vanadium carbide content. Easier than S90V
(more carbides) but harder than S30V (fewer carbides). Responds well to diamond
stones and ceramic. Typical sharpening session: 10-15 minutes to restore edge.

---

## Performance Context

**Best use cases**:
- Hard-use EDC knives (tough enough for abuse)
- Saltwater/marine environments (excellent corrosion resistance)
- Kitchen knives in professional settings (edge retention + rust resistance)
- One-knife solution (balances all properties exceptionally)

**Not ideal for**:
- Extremely fine edge work (S90V or ZDP-189 hold finer edges longer)
- Budget knives (MagnaCut is expensive due to PM process)
- Users without diamond sharpening tools

**Similar steels**:
- **S30V**: 6/10 edge, 6/10 tough, 7/10 corrosion - MagnaCut beats it in every category
- **M390**: 9/10 edge, 5/10 tough, 8/10 corrosion - Better edge retention, but less tough
- **LC200N**: 6/10 edge, 7/10 tough, 10/10 corrosion - Better rust resistance, worse edge retention
- **Cruwear**: 7/10 edge, 9/10 tough, 3/10 corrosion - Tougher, but not stainless

**The trade-off triangle**:
```
        Edge Retention (8)
              /\
             /  \
            /    \
           / Magn \
          /  aCut  \
   Tough (8) -------- Corrosion (9)
```

MagnaCut is exceptional because it doesn't sacrifice much in any category.
Most steels have 1-2 weaknesses; MagnaCut is strong across the board.

**Verdict**: The best "do-everything" stainless knife steel available as of 2024.
If you can only own one knife and use it hard, MagnaCut is the answer.
```

---

### Example 2: 1095 Carbon Steel

```markdown
## Steel: 1095

**Category**: Plain Carbon Steel
**Manufacturer**: Various (standardized AISI grade)

**Chemical Composition**:
- Carbon (C): 0.95%
- Manganese (Mn): 0.4%
- Chromium (Cr): 0%
- [No significant alloying elements]

---

## Performance Ratings

### Edge Retention: 5/10

**Analysis**:
High carbon (0.95%) allows hardening to 58-60 HRC, providing decent edge retention.
However, without carbide-forming elements (V, W, Mo), there are no hard carbide
particles to resist wear. Edge retention is purely from hardness of the steel
matrix. Comparable to mid-tier modern stainless (like AUS-8).

**Practical result**: Needs sharpening every 2-3 days of hard use (whittling, food prep).

### Toughness: 7/10

**Analysis**:
Simple carbon steel has excellent toughness when heat-treated correctly. No
large carbides to act as crack initiation points. Fine grain structure possible
with good heat treatment. Significantly tougher than stainless steels at same
hardness.

**Practical result**: Can baton, pry (gently), and abuse without chipping.

### Corrosion Resistance: 1/10

**Analysis**:
Zero chromium = zero rust resistance. Will develop surface rust (patina) within
hours if exposed to moisture. Requires oiling after each use. Not suitable for
humid environments, food prep (unless patina established), or forgetful users.

**Practical result**: WILL RUST. Accept this or choose stainless.

### Ease of Sharpening: 9/10

**Analysis**:
Very easy to sharpen due to simple carbide structure and lack of hard alloying
elements. Responds to any abrasive (even a river rock in a pinch). Can restore
sharp edge in 2-3 minutes with basic stone.

**Practical result**: Sharpens faster than any stainless steel.

---

## Performance Context

**Best use cases**:
- Bushcraft knives (easy field sharpening, tough)
- Learning knife sharpening (easy to sharpen, immediate feedback)
- Budget blades ($20-50 knives can perform excellently)
- Survival situations (can sharpen on found materials)
- Traditional/aesthetic appeal (patina, history)

**Not ideal for**:
- EDC in humid climates (rust)
- Kitchen use (food acids accelerate rust)
- Saltwater/marine (will rust overnight)
- Low-maintenance users (requires oiling)
- Corrosive environments (anything wet)

**Similar steels**:
- **1084**: 0.84% C - Slightly less edge retention, equally tough, equally rusts
- **1075**: 0.75% C - Tougher, worse edge retention, easier to sharpen
- **O1 tool steel**: Similar performance but oil quench (more forgiving heat treatment)

**The trade-off triangle**:
```
        Edge Retention (5)
              /\
             /  \
            /    \
           / 1095 \
          /        \
   Tough (7) -------- Corrosion (1)
```

1095 trades all corrosion resistance for toughness and sharpenability. It's
the opposite philosophy from stainless steels.

**Verdict**: Excellent if you're willing to maintain it (oil after use). Terrible
if you forget to maintain your knives. Popular in survival/bushcraft community
because you can sharpen it on a rock and it won't chip when batoning wood. Avoid
for EDC unless you live in a dry climate and are religious about oiling.
```

## Comparison Template

```markdown
## Steel Comparison: {{Steel A}} vs {{Steel B}}

|  | {{Steel A}} | {{Steel B}} | Winner |
|---|---|---|---|
| **Edge Retention** | {{X}}/10 | {{Y}}/10 | {{Winner}} |
| **Toughness** | {{X}}/10 | {{Y}}/10 | {{Winner}} |
| **Corrosion Resistance** | {{X}}/10 | {{Y}}/10 | {{Winner}} |
| **Ease of Sharpening** | {{X}}/10 | {{Y}}/10 | {{Winner}} |
| **Price** | {{$}} | {{$}} | {{Winner}} |

**Recommendation**:
- Choose **{{Steel A}}** if: {{Use case}}
- Choose **{{Steel B}}** if: {{Use case}}
```

## Common Steel Categories

### Budget Stainless (Everyday Knives)
- 420HC, 8Cr13MoV, AUS-8
- Ratings: 4-5 edge, 6-7 tough, 5-6 corrosion
- Easy to sharpen, decent performance, cheap

### Premium Stainless (Quality EDC)
- S30V, S35VN, VG-10, 154CM
- Ratings: 6-7 edge, 6 tough, 7-8 corrosion
- Good balance, industry standard

### Super Steels (High-End Performance)
- M390, S90V, 20CV, ZDP-189
- Ratings: 8-9 edge, 4-5 tough, 8-9 corrosion
- Excellent edge retention, harder to sharpen

### Powder Metallurgy Balanced (Best All-Around)
- CPM MagnaCut, CPM Cruwear (non-stainless)
- Ratings: 7-8 edge, 8-9 tough, 9 corrosion (MagnaCut) or 3 (Cruwear)
- Minimal compromises

### Carbon/Tool Steels (Traditional/Tough)
- 1095, O1, 52100, 3V
- Ratings: 5-7 edge, 7-9 tough, 1-3 corrosion
- Easy to sharpen, tough, but rust

## Output Format

```markdown
# Steel Analysis: {{Steel Name}}

## Composition
{{Chemical breakdown}}

## Performance Ratings
{{Edge / Tough / Corrosion / Sharpening}}

## Analysis
{{Explanation of why these ratings}}

## Practical Recommendations
{{Use cases, comparisons, verdict}}
```

Ratings are based on metallurgical principles, not marketing. A 7/10 steel is genuinely better than a 6/10 for that property.
