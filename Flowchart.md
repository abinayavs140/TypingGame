# TypeSpeed Challenge - Game Logic Flowchart & Pseudocode

## Game Flow Diagram

```
[START] → Page Load
    ↓
[INITIALIZE]
- Load word lists
- Load leaderboard from localStorage
- Setup event listeners
    ↓
[MENU SCREEN]
    ├── User selects difficulty → Update difficulty variable
    ├── Display instructions
    ├── Show leaderboard for selected difficulty
    ↓
[User clicks "Start Game"]
    ↓
[GAME INITIALIZATION]
- Reset all statistics (WPM, accuracy, score, etc.)
- Set timeLeft = 60
- currentWordIndex = 0
- Load and shuffle words
- Set startTime = current time
    ↓
[GAME SCREEN - PLAYING STATE]
    ├──────────────────────┐
    │  TIMER (runs every 1s)  │
    │  - Decrease timeLeft    │
    │  - Update display       │
    │  - Check if time = 0    │
    └──────────┬───────────┘
              │
              ↓
    [USER TYPES IN INPUT FIELD]
              │
              ↓
    [HANDLE TYPING EVENT]
              │
        ┌─────┼─────┐
        │           │
    [Still typing] [Word complete]
        │           │
        │           ↓
        │     [VALIDATE WORD]
        │           │
        │      ┌────┼────┐
        │      │         │
        │  [Correct]  [Incorrect]
        │      │         │
        │      │         │
        │  ├─ Add points   ├─ Count correct chars
        │  ├─ correctWords++  ├─ incorrectWords++
        │  └─ correctChars += wordLength
        │      │         │
        │      └────┬────┘
        │           │
        │     [UPDATE STATS]
        │     - Calculate WPM
        │     - Calculate accuracy
        │     - Update display
        │           │
        │     [MOVE TO NEXT WORD]
        │     currentWordIndex++
        │           │
        │     [RENDER WORDS]
        │     - Apply color coding
        │     - Show next 15 words
        │           │
        └─────────┼───────────┘
                │
                ↓
         [Loop continues]
         Until time = 0
                │
                ↓
        [TIME REACHES 0]
                │
                ↓
         [END GAME]
         - Stop timer
         - Calculate final stats
                │
                ↓
    [GAME OVER SCREEN]
    - Display final WPM
    - Display accuracy
    - Display correct/incorrect words
    - Display final score
                │
                ↓
    [SCORE > 0 ?]
        │       │
       Yes     No
        │       │
        ↓       ↓
  [SHOW NAME     [Skip]
   DIALOG]       │
        │       │
        ↓       │
  [User enters   │
   name]         │
        │       │
        ↓       │
  [SAVE SCORE]   │
  - Create score │
    object       │
  - Get existing │
    scores       │
  - Add new      │
    score        │
  - Save to      │
    localStorage │
        │       │
        └───┼───┘
            │
            ↓
    [USER CHOICE]
        ├──────────────┐
        │               │
  [Play Again]  [Back to Menu]
        │               │
        │               ↓
        │          [MENU SCREEN]
        │               │
        └───────┼───────┘
                │
          [Loop continues]
```

---

## Detailed Pseudocode

### Main Initialization
```
FUNCTION init()
    CALL loadWords()
    CALL loadLeaderboard()
    CALL setupEventListeners()
    SET gameState = "menu"
END FUNCTION

FUNCTION setupEventListeners()
    GET typingInput element
    ADD event listener for 'input' event → handleTyping
    
    GET playerNameInput element
    ADD event listener for 'keypress' event
        IF key is Enter THEN
            CALL saveScore()
        END IF
END FUNCTION
```

### Word Loading and Shuffling
```
FUNCTION loadWords()
    SET words = copy of wordLists[difficulty]
    
    // Fisher-Yates Shuffle Algorithm (Nested Loop)
    FOR i FROM words.length - 1 DOWN TO 1
        SET j = random integer between 0 and i
        SWAP words[i] WITH words[j]
    END FOR
END FUNCTION
```

### Starting the Game
```
FUNCTION startGame()
    IF words.length equals 0 THEN
        DISPLAY alert "Loading words, please wait..."
        RETURN
    END IF
    
    // Reset all variables
    SET gameState = "playing"
    SET currentWordIndex = 0
    SET typedText = ""
    SET startTime = current timestamp
    SET timeLeft = 60
    SET correctWords = 0
    SET incorrectWords = 0
    SET totalCharacters = 0
    SET correctCharacters = 0
    SET wpm = 0
    SET accuracy = 100
    SET score = 0
    
    CALL showScreen('gameScreen')
    CALL renderWords()
    CALL updateStats()
    CALL startTimer()
    
    // Focus input after delay
    AFTER 100ms
        FOCUS typing input
        CLEAR input value
    END AFTER
END FUNCTION
```

### Timer Logic
```
FUNCTION startTimer()
    IF timerInterval exists THEN
        CLEAR timerInterval
    END IF
    
    SET timerInterval = REPEAT every 1000ms
        DECREASE timeLeft by 1
        CALL updateStats()
        
        IF timeLeft <= 0 THEN
            CALL endGame()
        END IF
    END REPEAT
END FUNCTION
```

### Handling User Typing (Core Logic)
```
FUNCTION handleTyping(event)
    SET value = event.target.value
    SET currentWord = words[currentWordIndex]
    SET typedText = value
    
    CALL renderWords()  // Update visual feedback
    
    // Check if word is complete
    IF value ends with " " OR value equals currentWord THEN
        SET typedWord = trim(value)
        SET isCorrect = (typedWord equals currentWord)
        
        // Update total characters
        SET totalCharacters = totalCharacters + length of currentWord
        
        IF isCorrect THEN
            INCREMENT correctWords
            SET correctCharacters = correctCharacters + length of currentWord
            
            // Calculate points based on difficulty
            SET points = 10
            IF difficulty equals "medium" THEN
                SET points = 15
            ELSE IF difficulty equals "hard" THEN
                SET points = 25
            END IF
            
            SET score = score + points
        ELSE
            INCREMENT incorrectWords
            
            // Count correct characters in incorrect word (Nested Loop)
            SET correctChars = 0
            FOR i FROM 0 TO min(length of typedWord, length of currentWord)
                IF typedWord[i] equals currentWord[i] THEN
                    INCREMENT correctChars
                END IF
            END FOR
            SET correctCharacters = correctCharacters + correctChars
        END IF
        
        // Move to next word
        IF currentWordIndex < (words.length - 1) THEN
            INCREMENT currentWordIndex
        ELSE
            SET currentWordIndex = 0  // Restart list
        END IF
        
        // Clear input
        SET event.target.value = ""
        SET typedText = ""
        
        CALL renderWords()
        CALL updateStats()
    END IF
END FUNCTION
```

### Rendering Words with Color Coding
```
FUNCTION renderWords()
    GET wordsDisplay element
    GET currentWordDisplay element
    
    CLEAR wordsDisplay.innerHTML
    
    // Get next 15 words to display
    SET displayWords = words from currentWordIndex to (currentWordIndex + 15)
    
    // Loop through words (For Loop)
    FOR each word, index IN displayWords
        CREATE span element
        SET span.className = 'word'
        SET span.textContent = word
        SET span data-testid = 'word-' + index
        
        // Calculate actual index
        SET actualIndex = currentWordIndex + index
        
        // Apply color based on position
        IF actualIndex equals currentWordIndex THEN
            // Current word - check typing progress
            SET typed = trim(typedText)
            
            IF typed.length equals 0 THEN
                ADD class 'text-slate-700' to span
            ELSE
                SET isCorrectSoFar = true
                
                // Nested Loop - Check each character
                FOR i FROM 0 TO typed.length
                    IF typed[i] NOT equals word[i] THEN
                        SET isCorrectSoFar = false
                        BREAK
                    END IF
                END FOR
                
                IF isCorrectSoFar THEN
                    ADD class 'text-emerald-500' to span
                ELSE
                    ADD class 'text-rose-500' to span
                END IF
            END IF
        ELSE IF actualIndex < currentWordIndex THEN
            ADD class 'text-slate-400' to span  // Completed words
        ELSE
            ADD class 'text-slate-700' to span  // Upcoming words
        END IF
        
        APPEND span to wordsDisplay
    END FOR
    
    // Update current word display
    SET currentWordDisplay.textContent = words[currentWordIndex]
END FUNCTION
```

### Updating Statistics
```
FUNCTION updateStats()
    // Calculate WPM
    IF startTime exists THEN
        SET timeElapsed = (current time - startTime) / 1000 / 60  // in minutes
        IF timeElapsed > 0 THEN
            SET wpm = round(correctWords / timeElapsed)
        END IF
    END IF
    
    // Calculate Accuracy
    IF totalCharacters > 0 THEN
        SET accuracy = round((correctCharacters / totalCharacters) * 100)
    END IF
    
    // Update UI elements
    GET timeDisplay element
    GET wpmDisplay element
    GET accuracyDisplay element
    GET scoreDisplay element
    GET progressFill element
    
    SET timeDisplay.textContent = timeLeft + 's'
    SET wpmDisplay.textContent = wpm
    SET accuracyDisplay.textContent = accuracy + '%'
    SET scoreDisplay.textContent = score
    
    SET progress = (timeLeft / 60) * 100
    SET progressFill.style.width = progress + '%'
END FUNCTION
```

### Ending the Game
```
FUNCTION endGame()
    IF timerInterval exists THEN
        CLEAR timerInterval
        SET timerInterval = null
    END IF
    
    SET gameState = "gameOver"
    
    // Update final stats display
    SET finalWpm.textContent = wpm + ' WPM'
    SET finalAccuracy.textContent = accuracy + '%'
    SET finalCorrect.textContent = correctWords
    SET finalIncorrect.textContent = incorrectWords
    SET finalScore.textContent = score + ' points'
    
    CALL showScreen('gameOverScreen')
    
    // Show name dialog if player scored
    IF correctWords > 0 THEN
        AFTER 500ms
            CALL showNameDialog()
        END AFTER
    END IF
END FUNCTION
```

### Saving Score to Leaderboard
```
FUNCTION saveScore()
    GET playerNameInput element
    SET playerName = trim(playerNameInput.value)
    
    IF playerName is empty THEN
        DISPLAY alert "Please enter your name"
        RETURN
    END IF
    
    // Get existing scores from localStorage
    SET scoresJSON = localStorage.getItem('typingGameScores')
    IF scoresJSON is null THEN
        SET scores = empty array
    ELSE
        SET scores = parse JSON from scoresJSON
    END IF
    
    // Create new score object
    CREATE newScore object with:
        id = current timestamp as string
        player_name = playerName
        wpm = wpm
        accuracy = accuracy
        score = score
        difficulty = difficulty
        timestamp = current ISO date string
    
    ADD newScore to scores array
    
    // Save back to localStorage
    SET scoresJSON = stringify scores to JSON
    CALL localStorage.setItem('typingGameScores', scoresJSON)
    
    CALL closeNameDialog()
    DISPLAY alert "Score saved to leaderboard!"
    CALL loadLeaderboard()
END FUNCTION
```

### Loading Leaderboard
```
FUNCTION loadLeaderboard()
    GET leaderboardList element
    IF leaderboardList does not exist THEN
        RETURN
    END IF
    
    // Get scores from localStorage
    SET scoresJSON = localStorage.getItem('typingGameScores')
    IF scoresJSON is null THEN
        SET scores = empty array
    ELSE
        SET scores = parse JSON from scoresJSON
    END IF
    
    // Filter by difficulty and sort (Array methods with loops)
    SET filteredScores = empty array
    FOR each score IN scores  // Loop
        IF score.difficulty equals difficulty THEN
            ADD score to filteredScores
        END IF
    END FOR
    
    // Sort by score descending (uses comparison loop internally)
    SORT filteredScores by score property, descending order
    
    // Take top 10
    SET topScores = first 10 items from filteredScores
    
    CLEAR leaderboardList.innerHTML
    
    IF topScores.length equals 0 THEN
        SET leaderboardList.innerHTML = "<p class='no-scores'>No scores yet. Be the first!</p>"
        RETURN
    END IF
    
    // Render leaderboard entries (Loop)
    FOR each entry, index IN topScores
        CREATE div element
        SET div.className = 'leaderboard-entry'
        SET div data-testid = 'leaderboard-entry-' + index
        
        SET div.innerHTML = template with:
            rank: '#' + (index + 1)
            player_name: entry.player_name
            wpm: entry.wpm + ' WPM'
            accuracy: entry.accuracy + '%'
            score: entry.score + ' pts'
        
        APPEND div to leaderboardList
    END FOR
END FUNCTION
```

### Screen Management
```
FUNCTION showScreen(screenId)
    GET all elements with class 'screen'
    
    // Hide all screens (Loop)
    FOR each screen IN screens
        SET screen.style.display = 'none'
    END FOR
    
    // Show selected screen
    GET element with id = screenId
    SET screen.style.display = 'block'
END FUNCTION
```

---

## Algorithmic Complexity Analysis

### Time Complexity
- **Word Shuffling:** O(n) where n is number of words
- **Character Comparison:** O(m) where m is word length
- **Leaderboard Sorting:** O(n log n) where n is number of scores
- **Rendering Words:** O(15) = O(1) constant time (only 15 words)

### Space Complexity
- **Word Lists:** O(n) storage for word arrays
- **Leaderboard:** O(s) where s is number of saved scores
- **Game State:** O(1) constant variables

---

## Key Algorithms Used

1. **Fisher-Yates Shuffle** - Random word ordering
2. **Real-time WPM Calculation** - Time-based statistics
3. **Character-by-character Comparison** - Accuracy tracking
4. **Array Filtering & Sorting** - Leaderboard management
5. **Event-driven Programming** - User interaction handling
