# Lemon Clicker Bug Report

**Name:Haoyang Song**
**Tickets solved:** 1, 2, 3, 4, 5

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

---

## Ticket <2>: <Best score always shows 0>

### Actual cause

**File / function:** server\index.ts / app.get()

**What was wrong:** In line 53, it writes if (entries[i].score < best). Then best will always be zero(since score never get below 0).

### Fix

In line 53 in server\index.ts, it writes if (entries[i].score < best). Changed it to (entries[i].score > best).
Changing to > solves the bug since entries[i].score should be assigned to best if it is larger than best.

### How did you find it?

#### Backward tracing

1. **Symptom:** updateStats(stats: LeaderboardStats | null) must recieved stats.best being 0 in the end.
2. **Traced back to:** this.model.setStats(stats) updates the stats in refreshStats().
3. **Traced back to:** refreshStats gets stats from loadStatsFromServer() which gets stats from server\index.ts.
4. **Buggy code:** In line 53 in server\index.ts, it writes if (entries[i].score < best).

### Confirming the fix

In main menu, it shows Best:19 instead of Best:0

---

## Ticket <3>: <The lemon only lands in four spots>

### Actual cause

**File / function:** GameScreenView.ts / randomizeLemonPosition()

**What was wrong:** It always rounds Math.random() when generating randomX and randomY, which makes it only 0 or 1(on the corner of the screen).

### Fix

I deleted Math.round() and directly used Math.random() * (maxX - minX) + minX in calculating randomX and randomY.
It solves the issue that Math.round(Math.random()) only gives 0 or 1.

### How did you find it?

#### Hypothesis testing

Hypothesis: Since the lemon only appeared in four spots near the corners, I suspected that random number generates only minimum or maximum value.
How I tested it: I looked into randomizeLemonPosition() and checked Math.round(Math.random()). It can only return 0 or 1.
Result: I found randomizeLemonPosition() only generates two possible values for each axis, the lemon could only appear in four positions.

### Confirming the fix

I played the game and the position of the lemon is now randomized.

---

## Ticket <4>: <Stuck on the Game Over screen>

### Actual cause

<!-- Which file and function was the bug in, and what was wrong with the code?
     Explain why that code produced the behavior described in the ticket. -->

**File / function:** GameScreenController.ts / endGame()

**What was wrong:** It writes this.stopTimer, which never calls this.stopTimer().

### Fix

I changed GameScreenController.ts, line 87 of endGame()  this.stopTimer; to this.stopTimer(). So it actually stops the timer.

### How did you find it?

#### Backward tracing

1. **Symptom:** The Game Over sound kept replaying every second after the countdown reached zero.
2. **Traced back to:** ResultsScreenController.showResultsFromServer() plays the sound when it shows the results screen. I followed its caller to App.switchToScreen(), which calls it each time the app switches to the result screen.
3. **Traced back to:** GameScreenController.endGame() switches to the result screen. I followed its caller to startTimer(), where the interval calls endGame() every second as long as timeRemaining <= 0
4. **Buggy code:** In GameScreenController.ts, line 87 of endGame() writes this.stopTimer;. The missing parentheses meant that stopTimer() never ran, timeRemaining <= 0 stayed true.

### Confirming the fix

I played the game and confirmed that the Game Over sound played once and the score was saved once.

---

## Ticket <5>: <Leaderboard dates show "undefined">

### Actual cause

**File / function:** server/index.ts / app.post("/api/leaderboard"...)

**What was wrong:** Line 37, the server saved new score’s date under time, while ResultsScreenView.updateLeaderboard() read entry.timestamp.

### Fix

I changed time to timestamp and updated type LeaderboardEntry = { score: number; timestamp: string }. So the field names are aligned.

### How did you find it?

#### Backward tracing

1. **Symptom:** The Game Over leaderboard showed the correct scores, but the date next to each newly saved score appeared as undefined.
2. **Traced back to:** In ResultsScreenView.updateLeaderboard(), I saw that the date is displayed using entry.timestamp. I followed the entries argument back to the results controller.
3. **Traced back to:** ResultsScreenController.showResultsFromServer() passes the leaderboard returned by submitScoreToServer() to the view. I followed that to the /api/leaderboard in index.ts in server.
4. **Buggy code:** In server/index.ts, line 37 saves the date under time. The frontend reads timestamp, so that property is undefined.

### Confirming the fix

I played the game and I see my new score with correct data on the result screen.