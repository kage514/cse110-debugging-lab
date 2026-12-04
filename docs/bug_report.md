# Lemon Clicker Bug Report

**Name:Haoyang Song**
**Tickets solved: 1** <!-- e.g. 1, 2, 3, 5, 6 (at least five) -->

Copy the template below once for each ticket you solved. 

---

## Ticket <number>: <ticket title>

### Actual cause

<!-- Which file and function was the bug in, and what was wrong with the code?
     Explain why that code produced the behavior described in the ticket. -->

**File / function:**

**What was wrong:**

### Fix

<!-- What did you change, and why does that change fix the problem? -->

### How did you find it?

#### Hypothesis testing

**What hypothesis ultimately led you to identify the buggy code, and why?**

#### Backward tracing

<!-- Start from the symptom you saw and work backwards, one step at a time,
     until you reach the buggy line. For each step, note where you looked
     and what you saw there. Add steps as needed. -->

1. **Symptom:** <!-- what you saw, e.g. text on screen, console error -->
2. **Traced back to:** <!-- where that came from, e.g. a function, a request in the Network tab, a server log -->
3. **Traced back to:**
4. **Buggy code:** <!-- the file, function and line where the trace ended -->

<!-- It is okay to use your judgement here in limiting the number of traceback steps. We want to understand your 
    reasoning for how you discovered where the bug was -->

### Confirming the fix

<!-- How did you confirm the problem is gone? -->

---

## Ticket <1>: <Stats always say "Stats unavailable">

### Actual cause


**File / function:**
File: src\MenuScreen\MenuScreenController.ts / Function: loadStatsFromServer()

**What was wrong:**
loadStatsFromServer requested /api/stat. But the in server\index.ts, the route is defined as /api/stats.
The missing s caused the request to fail and stats in updateStats() to be null.

### Fix

I changed /api/stat in loadStatsFromServer() to /api/stats. This fixed the problem since it is aligned with server\index.ts.

### How did you find it?

#### Backward tracing

1. **Symptom:** The start screen displayed “Stats unavailable” even though the leaderboard contained a saved score.
2. **Traced back to:** I started in MenuScreenView.updateStats() at this.statsText.text("Stats unavailable"). That line runs when stats is null, so I looked for where updateStats() gets its argument.
3. **Traced back to:** In MenuScreenController.refreshStats(), I saw that stats starts as null and stays null if loadStatsFromServer() throws. I followed that call.
4. **Traced back to:** In loadStatsFromServer(), the code looks for information in /api/stat, so I narrowed it down to server\index.ts and loadStatsFromServer()
5. **Buggy code:** loadStatsFromServer() calls fetch("/api/stat"). The missing s causes Express to fail.

### Confirming the fix

The Stats unavailable dissapeared and states are shown on the menu.
