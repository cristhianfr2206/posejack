# 🎯 Jumping Jack Detection Guide

## Why Your Jumping Jacks Might Not Count

The improved detection algorithm is now **much more accurate** but requires proper form. Here's everything you need to know:

---

## ✅ Perfect Jumping Jack Form

### OPEN Position (Arms Up)
```
    \O/     <- Hands HIGH above head
     |      <- Body centered
    / \     <- Feet WIDE apart
```

**Requirements:**
- ✋ **Hands:** WAY above your head (not just shoulder level)
- ✋ **Arms:** Spread WIDE apart (like making a star shape)
- 🦶 **Feet:** Jump OUT so legs are WIDE (shoulder width or more)
- ⏱️ **Hold:** Stay in this position for ~0.5 seconds

### CLOSE Position (Arms Down)
```
     O      <- Hands at sides
    /|\     <- Body centered  
     |      <- Feet TOGETHER
    / \     
```

**Requirements:**
- ✋ **Hands:** DOWN at your sides (below hip level)
- 🦶 **Feet:** Land TOGETHER (touching or very close)
- ⏱️ **Hold:** Stay in this position for ~0.5 seconds

---

## 📊 Understanding the Debug Bar

At the **top of the video**, you'll see a green debug bar showing:

```
✋ 🟢 UP | 🦶 🟢 APART | Confirm: 5/6
```

### What it means:
- **✋ Hands Status:**
  - 🟢 **UP** = Hands detected above head ✓
  - 🔴 **DOWN** = Hands at sides ✓
  - 🟡 **MID** = Hands in middle (won't count) ✗

- **🦶 Feet Status:**
  - 🟢 **APART** = Feet wide enough ✓
  - 🔴 **CLOSE** = Feet together ✓
  - 🟡 **MID** = Feet in middle position (won't count) ✗

- **Confirm Counter:**
  - Shows `5/6` = You've held the position for 5 frames, need 6 to confirm
  - When it reaches the target (like `6/6`), the phase changes
  - Lower sensitivity = fewer frames needed

---

## 🎯 Step-by-Step Testing

### 1. Position Yourself
- Stand **5-7 feet** back from camera
- Make sure **FULL BODY** is visible (head to feet)
- **Good lighting** - don't backlight yourself

### 2. Start Simple
- Click **▶ Start**
- Stand still in CLOSE position (arms down, feet together)
- Watch debug bar - should show: `✋ 🔴 DOWN | 🦶 🔴 CLOSE`
- Wait for "Phase: CLOSE" to appear

### 3. Test OPEN Position
- Jump UP with arms spreading WIDE above head
- Jump OUT with feet spreading WIDE apart
- **Hold the star pose** for 1 full second
- Watch debug bar change to: `✋ 🟢 UP | 🦶 🟢 APART`
- Phase should change to "OPEN"

### 4. Test CLOSE Position
- Jump back to standing position
- Arms down at sides, feet together
- **Hold still** for 1 second
- Should count as **1 REP** and show "✓ REP!" on screen

---

## ⚙️ Adjusting Sensitivity

Use the **Sensitivity slider** to tune detection:

### If Counting Too Many (False Positives):
- **Increase slider** to 0.7 - 0.9
- This requires holding positions longer (8 frames)
- More strict = fewer false counts

### If NOT Counting Enough (False Negatives):
- **Decrease slider** to 0.1 - 0.3
- This accepts positions faster (3-4 frames)
- More sensitive = easier to count

### Recommended Setting:
- **0.5** = Balanced (default)
- **0.3** = Good for fast jumping jacks
- **0.7** = Good for slow, controlled movements

---

## 🚫 Common Mistakes

### ❌ Don't Do This:
1. **Hands not high enough**
   - Raising arms to shoulder level ≠ arms up
   - Must be **above head** with arms WIDE

2. **Feet not wide enough**
   - Tiny jump = won't register
   - Must spread **beyond shoulder width**

3. **Moving too fast**
   - Jumping without holding positions
   - Hold each position for **at least 0.5 seconds**

4. **Body out of frame**
   - Camera can't see full body
   - Step back until head AND feet are visible

5. **Poor lighting**
   - Dark room = low confidence keypoints
   - Face a window or light source

---

## 🔬 Technical Details

### Multi-Frame Confirmation
The app doesn't count immediately - it requires:
- **3-8 consecutive frames** where all conditions are met
- This prevents false counts from:
  - Quick hand movements
  - Detection jitter
  - Partial movements
  - Transitional poses

### Why This is Better
✅ **More Accurate:** Fewer false positives  
✅ **More Reliable:** Counts only complete movements  
✅ **More Forgiving:** Works with different body types  
✅ **Better Feedback:** Debug bar shows exactly what's detected  

---

## 💡 Pro Tips

1. **Watch the Debug Bar** - It's your friend!
   - If stuck at 🟡 MID, adjust your position
   - Watch the confirm counter increase

2. **Start Slow** - Do one perfect jumping jack
   - Exaggerate the OPEN position (wide star)
   - Exaggerate the CLOSE position (tight together)
   - Once working, speed up gradually

3. **Adjust Distance** - Find your sweet spot
   - Too close = body parts cut off
   - Too far = low confidence detection
   - 5-7 feet is usually perfect

4. **Use Sensitivity** - Tune for your style
   - Fast jumping jacks? Lower sensitivity (0.2-0.4)
   - Slow form-focused? Higher sensitivity (0.6-0.8)

5. **Check Phase Display** - Middle panel
   - Should alternate: CLOSE → OPEN → CLOSE → OPEN
   - If stuck on one phase, your form needs adjustment

---

## 📈 Performance Benchmarks

**Good Session:**
- FPS: 25-35
- Phase transitions: Clean and obvious
- Rep count matches actual jumps

**Poor Session:**
- FPS: < 20 (need better hardware/lighting)
- Phase stuck or rapid flickering
- Missed reps

---

## 🎬 Quick Start Checklist

Before clicking Start:
- [ ] Camera permission granted
- [ ] Full body visible in frame
- [ ] Good lighting on face/body
- [ ] Standing 5-7 feet from camera
- [ ] Tested CLOSE position (debug shows 🔴 DOWN + 🔴 CLOSE)
- [ ] Tested OPEN position (debug shows 🟢 UP + 🟢 APART)

During workout:
- [ ] Hold each position for 0.5+ seconds
- [ ] Watch confirm counter reach target
- [ ] See phase change in stats panel
- [ ] Get "✓ REP!" animation on good reps

---

## 🐛 Still Having Issues?

### Debug Checklist:
1. Open browser console (F12) - check for errors
2. Watch FPS counter - should be 25+
3. Check debug bar - what does it show?
4. Try toggling Keypoints/Skeleton - can you see them clearly?
5. Take a snapshot - does skeleton align with your body?

### Reset and Try Again:
1. Click **Reset** button
2. Stand in CLOSE position first
3. Hold for 2 seconds until Phase shows "CLOSE"
4. Then do ONE perfect jumping jack
5. Should count immediately

---

Happy jumping! 🤸‍♂️🤸‍♀️

The new algorithm is designed to be **accurate over fast**, so take your time with each position!
