---
name: nebraska-workout-planner
description: "Creates periodized strength training programs based on old-school powerlifting principles. Use when: (1) User requests workout plan, strength training program, or powerlifting routine, (2) User mentions 'Nebraska method', conjugate method, or classic strength training, (3) Planning training cycles for squat, bench, deadlift, (4) User wants periodized programming (not just random workouts), (5) Focus on building absolute strength."
---

# Nebraska Workout Planner

## Overview

Generates periodized strength training programs based on old-school powerlifting principles: linear progression, wave loading, and conjugate methods.

## Core Principles

### 1. The Big Three
Focus on:
- **Squat** (back squat)
- **Bench Press**
- **Deadlift**

### 2. Progressive Overload
Systematically increase weight, volume, or intensity over time.

### 3. Periodization
Organize training into cycles:
- **Microcycle**: 1 week
- **Mesocycle**: 4-6 weeks (one training phase)
- **Macrocycle**: 12-16 weeks (full program to competition/test)

### 4. Recovery
Heavy lifting requires recovery. Train hard, but not constantly maximal.

## Workflow

### 1. Assess Current Levels

```markdown
## Starting Point Assessment

**Current 1-Rep Maxes** (1RM or estimated):
- Squat: {{lbs}}
- Bench: {{lbs}}
- Deadlift: {{lbs}}

**Training experience**:
- [ ] Beginner (<6 months)
- [ ] Intermediate (6 months - 2 years)
- [ ] Advanced (2+ years)

**Training frequency**:
- Days per week available: {{3-5}}
- Session length: {{60-90 min}}

**Goals**:
- [ ] General strength
- [ ] Powerlifting competition
- [ ] Specific lift improvement

**Injury history/limitations**:
{{Any restrictions}}
```

### 2. Design Program Structure

#### For Intermediate Lifters (Recommended): 4-Day Upper/Lower Split

```markdown
## Weekly Structure

**Monday**: Squat Focus
**Tuesday**: Bench Focus
**Thursday**: Deadlift Focus
**Friday**: Assistance/Volume Day

Rest: Wednesday, Weekend
```

#### For Advanced: 5-Day Conjugate-Style Split

```markdown
## Weekly Structure

**Monday**: Max Effort Lower (heavy squat variation)
**Tuesday**: Max Effort Upper (heavy bench variation)
**Thursday**: Dynamic Effort Lower (speed squats/deadlifts)
**Friday**: Dynamic Effort Upper (speed bench)
**Saturday**: Assistance/Weak Point Work

Rest: Wednesday, Sunday
```

### 3. Apply Periodization Model

#### Linear Periodization (Beginner/Intermediate)

Simple wave: High volume → Low volume, Low intensity → High intensity

**Week 1-4**: Hypertrophy Phase
- Sets × Reps: 4×8-10
- Intensity: 65-75% of 1RM
- Goal: Build muscle mass

**Week 5-8**: Strength Phase
- Sets × Reps: 5×5
- Intensity: 75-85% of 1RM
- Goal: Build strength base

**Week 9-11**: Peaking Phase
- Sets × Reps: 3×3, then 5×2, then singles
- Intensity: 85-95% of 1RM
- Goal: Prepare for max attempt

**Week 12**: Deload / Test
- Test new 1RM or take easy week

#### Wave Loading (Intermediate/Advanced)

Vary intensity within each week:

```
Week 1: 5×5 @ 80%
Week 2: 3×3 @ 85%
Week 3: 5×2 @ 90%
Week 4: Deload (5×5 @ 70%)
[Repeat with higher percentages]
```

### 4. Program Each Lift

#### Squat Day (Example: Week 1, Strength Phase)

```markdown
## Monday: Squat Focus

### Main Movement: Back Squat
- **Working Sets**: 5 sets × 5 reps @ 80% 1RM ({{lbs}})
- **Tempo**: Controlled descent (3 sec), explosive up
- **Rest**: 3-4 minutes between sets

**Warm-up**:
- Empty bar: 2×10
- 50% 1RM: 1×5
- 65% 1RM: 1×3
- 75% 1RM: 1×2
- **Working weight** (80%): 5×5

### Accessory 1: Front Squat
- **Sets × Reps**: 3×6-8 @ 65% back squat 1RM
- **Purpose**: Quad emphasis, core strength
- **Rest**: 2-3 min

### Accessory 2: Romanian Deadlift
- **Sets × Reps**: 3×10
- **Purpose**: Posterior chain, hamstring strength
- **Rest**: 2 min

### Accessory 3: Ab Work
- **Exercise**: Weighted planks or ab wheel
- **Sets × Time**: 3×60 sec
- **Purpose**: Core stability for squats

**Total session time**: ~75 minutes
```

#### Bench Day (Example)

```markdown
## Tuesday: Bench Focus

### Main Movement: Bench Press
- **Working Sets**: 5×5 @ 80% 1RM ({{lbs}})
- **Grip**: Competition grip (index finger on ring)
- **Paused**: 1-sec pause on chest
- **Rest**: 3-4 min

### Accessory 1: Close-Grip Bench
- **Sets × Reps**: 4×6 @ 70% bench 1RM
- **Purpose**: Tricep strength, lockout power
- **Rest**: 2-3 min

### Accessory 2: Barbell Rows
- **Sets × Reps**: 4×8
- **Purpose**: Back strength (stabilizes bench), muscle balance
- **Rest**: 2 min

### Accessory 3: Overhead Press
- **Sets × Reps**: 3×8
- **Purpose**: Shoulder strength, mass
- **Rest**: 2 min

### Accessory 4: Tricep Work
- **Exercise**: Dips or skull crushers
- **Sets × Reps**: 3×10-12
- **Rest**: 90 sec
```

#### Deadlift Day (Example)

```markdown
## Thursday: Deadlift Focus

### Main Movement: Deadlift (Conventional or Sumo)
- **Working Sets**: 5×3 @ 82% 1RM ({{lbs}})
- **Note**: Deadlift responds better to lower reps (more taxing on CNS)
- **Rest**: 4-5 min

### Accessory 1: Deficit Deadlift
- **Sets × Reps**: 3×5 @ 70% deadlift 1RM
- **Setup**: Stand on 2-inch platform
- **Purpose**: Strengthen off-floor position
- **Rest**: 3 min

### Accessory 2: Good Mornings
- **Sets × Reps**: 3×8
- **Purpose**: Posterior chain, lower back strength
- **Rest**: 2 min

### Accessory 3: Weighted Pull-ups
- **Sets × Reps**: 4×6-8
- **Purpose**: Grip strength, lat development
- **Rest**: 2-3 min

### Accessory 4: Farmer's Walks
- **Sets × Distance**: 3×100 feet (heavy)
- **Purpose**: Grip endurance, core
- **Rest**: 2 min
```

#### Assistance/Volume Day (Friday)

```markdown
## Friday: Hypertrophy / Weak Point Work

**Purpose**: Build muscle mass, address weak points, higher volume

### Lower Body
- **Leg Press**: 4×15
- **Leg Curl**: 4×12
- **Walking Lunges**: 3×20 steps
- **Calf Raises**: 4×15

### Upper Body
- **Incline Dumbbell Bench**: 4×10
- **Cable Rows**: 4×12
- **Lateral Raises**: 4×15
- **Face Pulls**: 3×20

### Core
- **Hanging Leg Raises**: 3×12
- **Suitcase Carries**: 3×100 ft each side

**Intensity**: Lighter weight, higher reps, shorter rest (60-90 sec)
**Purpose**: Volume without CNS fatigue
```

## 12-Week Program Example

### Phase 1: Hypertrophy (Weeks 1-4)

| Week | Squat | Bench | Deadlift | Notes |
|------|-------|-------|----------|-------|
| 1 | 4×10 @ 65% | 4×10 @ 65% | 4×8 @ 65% | Build work capacity |
| 2 | 4×8 @ 70% | 4×8 @ 70% | 4×6 @ 70% | Increase intensity |
| 3 | 5×8 @ 72% | 5×8 @ 72% | 5×6 @ 72% | Peak volume |
| 4 | 3×8 @ 65% | 3×8 @ 65% | 3×6 @ 65% | Deload |

### Phase 2: Strength (Weeks 5-8)

| Week | Squat | Bench | Deadlift | Notes |
|------|-------|-------|----------|-------|
| 5 | 5×5 @ 77% | 5×5 @ 77% | 5×3 @ 80% | Build strength base |
| 6 | 5×5 @ 80% | 5×5 @ 80% | 5×3 @ 82% | |
| 7 | 5×5 @ 82% | 5×5 @ 82% | 5×3 @ 85% | |
| 8 | 4×5 @ 75% | 4×5 @ 75% | 4×3 @ 77% | Deload |

### Phase 3: Peaking (Weeks 9-11)

| Week | Squat | Bench | Deadlift | Notes |
|------|-------|-------|----------|-------|
| 9 | 5×3 @ 85% | 5×3 @ 85% | 5×2 @ 87% | Low volume, high intensity |
| 10 | 3×2 @ 90% | 3×2 @ 90% | 3×1 @ 92% | |
| 11 | 2×1 @ 95% | 2×1 @ 95% | 1×1 @ 95% | Openers |

### Week 12: Test Week

- Monday: Test Squat 1RM
- Wednesday: Test Bench 1RM
- Friday: Test Deadlift 1RM

## Accessory Exercise Selection

### For Weak Points

**Weak off the floor (deadlift)**:
- Deficit deadlifts
- Paused deadlifts (1-inch off floor)
- Front squats (quad strength)

**Weak lockout (deadlift)**:
- Rack pulls (above knee)
- Romanian deadlifts
- Glute-ham raises

**Weak out of the hole (squat)**:
- Pause squats (3-sec bottom)
- Box squats
- Front squats

**Weak lockout (bench)**:
- Close-grip bench
- Board presses
- Tricep work (dips, extensions)

**Weak off chest (bench)**:
- Paused bench (3-sec chest)
- Spoto press (1-inch from chest)
- Dumbbell bench (greater ROM)

## Deload Weeks

Every 4th week:
- Reduce intensity by 15-20% OR
- Reduce volume by 40-50%
- Maintain movement patterns (don't skip lifts entirely)
- Focus on technique, mobility, recovery

**Example Deload**:
```
If Week 3 was: 5×5 @ 82%
Week 4 deload: 3×5 @ 70% OR 5×3 @ 82%
```

## Nutrition and Recovery

```markdown
## Recovery Protocols

### Nutrition
- **Protein**: 0.8-1g per lb bodyweight
- **Calories**: Slight surplus (~250-500 cal) for strength gain
- **Pre-workout**: Carbs 1-2 hours before (oatmeal, rice, fruit)
- **Post-workout**: Protein + carbs within 2 hours

### Sleep
- **Target**: 7-9 hours per night
- Strength gains happen during recovery, not in the gym

### Mobility
- **Daily**: 10-15 min of stretching/foam rolling
- **Focus areas**: Hips, ankles, thoracic spine, shoulders

### Active Recovery
- Light cardio (walking, swimming) on rest days
- Improves blood flow, aids recovery
- Avoid intense cardio (interferes with strength adaptations)
```

## Program Customization

### If Training 3 Days/Week

```
Monday: Squat + accessories
Wednesday: Bench + accessories
Friday: Deadlift + accessories

(Add squat/bench/deadlift variations on each day)
```

### If Training 5 Days/Week

Use conjugate method (see structure above) with max effort and dynamic effort days.

### If Focusing on One Lift

Increase frequency of that lift:
- Squat emphasis: Squat 3× per week (heavy, medium, light)
- Bench emphasis: Bench 3-4× per week (high frequency works well for bench)
- Deadlift emphasis: Deadlift 1-2× per week (very taxing, less frequency)

## Output Format

```markdown
# 12-Week Strength Program: {{Name}}

## Goals
{{Squat: X → Y lbs, Bench: A → B lbs, Deadlift: C → D lbs}}

## Program Structure
{{4-day split, 5-day split, etc.}}

---

## Phase 1: Hypertrophy (Weeks 1-4)

### Week 1

#### Monday: Squat Day
{{Detailed workout}}

#### Tuesday: Bench Day
{{Detailed workout}}

#### Thursday: Deadlift Day
{{Detailed workout}}

#### Friday: Assistance Day
{{Detailed workout}}

[Repeat for Weeks 2-4 with updated percentages]

---

## Phase 2: Strength (Weeks 5-8)
[Detailed weekly breakdowns]

---

## Phase 3: Peaking (Weeks 9-11)
[Detailed weekly breakdowns]

---

## Week 12: Testing
[1RM test protocol]

---

## Progression Rules

**If you complete all sets/reps**:
- Increase weight by {{2.5-5 lbs}} next session

**If you miss reps**:
- Repeat same weight next session
- If you miss 2 sessions in a row, reduce weight by 10% and rebuild

---

## Recovery Guidelines
{{Nutrition, sleep, mobility recommendations}}
```

## Common Mistakes to Avoid

- ❌ Going too heavy too soon (leave 1-2 reps in tank)
- ❌ Skipping deload weeks (leads to burnout/injury)
- ❌ Too much volume (more isn't always better)
- ❌ Neglecting accessories (weak points will limit main lifts)
- ❌ Poor recovery (strength is built outside the gym)
- ❌ Ego lifting (form > weight)

## When to Test 1RM

- After 12-week program
- After peaking phase (Week 11-12)
- Before competition
- **NOT** during hypertrophy or strength phases (you're accumulating fatigue)

Old-school strength training works because it's simple, progressive, and respects recovery. Lift heavy, eat well, sleep hard, repeat.
