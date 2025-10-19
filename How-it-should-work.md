# Conversational Language Learning App
## Product Specification Document

---

## Executive Summary

A language learning application that combines spaced repetition algorithms with engaging, AI-generated conversations to maximize vocabulary retention while eliminating the monotony of traditional flashcard systems. The app integrates vocabulary review seamlessly into dynamic dialogues, making learning feel like natural communication rather than memorization.

---

## Core Problem Statement

**Traditional SRS systems (Anki) suffer from:**
- Repetitive, context-free learning that feels tedious
- Passive recognition over active production
- Lack of emotional engagement with material
- Difficulty remembering words despite repeated exposure
- No practical application of vocabulary in realistic contexts

**Solution:** Embed spaced repetition into conversational contexts where users actively produce language while engaging with interesting content.

---

## Product Vision

Create a daily language learning ritual that feels more like reading an engaging story or having a stimulating conversation than "studying," while delivering superior retention through contextual learning and active recall.

---

## Core Features

### 1. Vocabulary Scoring System

**Database Structure:**
- Track 5,000 most common words in target language (French initially)
- Each word has:
  - **Proficiency score** (0-100)
  - **Last reviewed date**
  - **Review interval** (using FSRS algorithm)
  - **Error history** (types of mistakes, contexts)
  - **Exposure count** (times seen vs. used correctly)
  - **Context tags** (topics where word appeared)

**Scoring Logic:**
- Initial score: 0 (unseen)
- +15 points: Used correctly in conversation
- +10 points: Recognized but needed hints
- +5 points: Exposed to word (saw but didn't use)
- -10 points: Used incorrectly
- -5 points: Clicked for translation

### 2. Session Configuration

**User Sets:**
- **Learning duration:** 10-30 minutes (slider)
- **Topic preference:** (optional)
  - Specific interest (history, cooking, technology, culture)
  - Historical period (e.g., "France in 1650")
  - Thematic focus (daily life, philosophy, adventure)
  - Random/Surprise me
- **Difficulty balance:** (slider)
  - More review ← → More new words
- **Conversation style:**
  - Storytelling (narrative-driven)
  - Dialogue (back-and-forth chat)
  - Debate (opinion exchange)
  - Tutorial (learning about a subject)

### 3. Intelligent Conversation Generation

**AI Conversation Engine:**

The system generates conversations that:
- Integrate target vocabulary based on SRS algorithm
- Maintain natural narrative flow
- Adapt difficulty based on user performance
- Keep topics engaging and contextually rich

**Word Selection Logic:**
```
Each session includes:
- 30-40% words due for review (SRS-prioritized)
- 20-30% new words (frequency-ranked from top 5000)
- 20-30% recently learned words (reinforcement)
- 10-20% advanced vocabulary (stretch goals)
```

**Conversation Opening:**
- AI begins with 3-5 sentences setting the scene
- Naturally incorporates 5-8 target words
- Provides enough context for comprehension
- Ends with an engaging prompt for user response

### 4. Interactive Reading Experience

**Word Interaction:**
When user encounters unfamiliar words in AI's message:

1. **First tap:** Show contextual hint
   - Example sentence from different context
   - Synonym in target language
   - Visual representation (if applicable)

2. **Second tap:** Show L1 translation
   - Brief definition
   - Part of speech
   - Register (formal/informal)

3. **Backend action:**
   - Log as "needed assistance"
   - Adjust proficiency score (-5)
   - Schedule earlier review

**Visual Design:**
- Target vocabulary subtly highlighted (soft underline)
- Tappable words show ripple effect
- Smooth reveal animations for hints

### 5. User Response System

**Word Bank Feature:**

Instead of requiring specific words, the app provides:
- **Suggested words** (6-10 words from SRS queue)
- Displayed in a draggable word bank below the conversation
- Color-coded by familiarity:
  - 🔴 New words (never used)
  - 🟡 Learning (used 1-3 times)
  - 🟢 Familiar (used 4+ times correctly)

**XP System:**
```
Base XP calculation:
- Use suggested new word correctly: +15 XP
- Use suggested review word correctly: +10 XP
- Use any word creatively/correctly: +5 XP
- Use synonym of suggested word: +8 XP
- Minimum threshold: Use 3+ suggested words per response

Bonus multipliers:
- Creative sentence structure: +20%
- Idiomatic usage: +30%
- No errors in response: +50%
```

**Input Methods:**
- Free-text typing (primary)
- Drag-and-drop word assembly (assisted mode)
- Voice input (future feature)

### 6. Real-Time Error Handling

**Subtle Correction Approach:**

Instead of interrupting the conversation, the AI uses natural recasting:

**User writes:** *"Hier, je suis allé au magasin et j'ai acheté des pain."*

**AI responds:** *"Ah, tu as acheté **du pain** hier ? Quel type de pain préfères-tu ?"*

The correction is embedded naturally while continuing the conversation.

**Backend Processing:**
- NLP engine detects errors (grammar, vocabulary, syntax)
- Categorizes error type (article, conjugation, gender, etc.)
- Logs for end-of-session review
- Adjusts proficiency scores for affected words
- Identifies patterns across sessions

**Error Categories Tracked:**
- Gender agreement errors
- Verb conjugation mistakes
- Preposition misuse
- Word order problems
- False cognates
- Register mismatches

### 7. Conversation Flow Mechanics

**Dynamic Adaptation:**

The AI adjusts based on real-time performance:
- **User struggling?** → Simplify vocabulary, add more context
- **User excelling?** → Introduce more new words, complex structures
- **User engaged?** → Extend conversation slightly beyond time limit
- **User frustrated?** → Offer encouragement, reduce difficulty

**Conversation Arc:**
```
Minutes 0-3: Setup & Context
- Establish scenario
- Introduce 5-8 target words
- Build engagement

Minutes 3-8: Development (10-min session) / 3-20 (30-min session)
- User produces 3-8 responses
- AI weaves in new vocabulary
- Natural conversation progression
- Real-time recasting of errors

Final 2-3 minutes: Resolution
- Conversation reaches natural conclusion
- AI ensures all target words appeared at least once
- Smooth transition to review phase
```

### 8. End-of-Session Review

**Three-Part Review Structure:**

#### Part A: Conversation Highlights (1-2 min)
- **Success Moments:** Replay 2-3 exchanges where user used new words perfectly
  - Show original message with XP earned
  - Brief congratulatory message
- **Milestone Tracker:** "You've now used 'épanouir' correctly 5 times!"

#### Part B: Error Correction (2-4 min)
- **Pattern Recognition:** "I noticed you sometimes confuse *son* and *sa*..."
- **Targeted Explanations:** Brief grammar tip with examples
- **Corrected Sentences:** Show user's original + corrected version side-by-side
- **Practice Opportunity:** 1-2 quick exercises addressing major errors

#### Part C: Flashcard Reinforcement (3-5 min)
Only for words where user:
- Needed translation help (clicked twice)
- Used incorrectly
- Failed to use when suggested

**Flashcard Format:**
- **Front:** Target language word + context sentence from the conversation
- **Back:** Translation + example from session
- **Options:** Mark as "Got it" / "Still learning" / "Need more practice"

**Session Summary Dashboard:**
```
Today's Progress:
─────────────────────────────
✓ New words learned: 8
✓ Words reviewed: 15
✓ Accuracy rate: 87%
✓ XP earned: 245 (+15 level bonus)
✓ Streak: 7 days 🔥

Top achievements:
🌟 Used "néanmoins" correctly for the first time
🌟 Perfect gender agreement in all responses
🌟 Hit 500 total words exposure milestone
```

### 9. Progress Visualization

**Vocabulary Heat Map:**
- Visual grid of all 5,000 words
- Color-coded by proficiency:
  - ⬜ Gray: Never seen
  - 🟦 Light blue: Exposed (seen 1-2 times)
  - 🟨 Yellow: Learning (seen 3-5 times)
  - 🟧 Orange: Familiar (seen 6-10 times)
  - 🟩 Green: Mastered (90+ score)
- Click any word to see:
  - Usage history
  - Context examples from past conversations
  - Next review date

**Skill Tree Progression:**
- Organize vocabulary by:
  - **Frequency tiers** (Top 100, 101-500, 501-1000...)
  - **Thematic domains** (Food, Travel, Emotions, Abstract concepts)
  - **Grammar complexity** (Present tense → Subjunctive)
- Unlock new domains by mastering prerequisites
- Visual satisfaction as branches "light up"

**Analytics Dashboard:**
```
Your Learning Stats:
─────────────────────────────
Total vocabulary: 347 / 5000
Mastered: 89 words
Learning: 156 words
Due for review: 23 words

Estimated time to 1000 words: 4 months
Current learning rate: 6.5 words/day

Strongest areas:
1. Food & Dining (89% accuracy)
2. Daily Routines (84% accuracy)
3. Travel (81% accuracy)

Focus areas:
1. Abstract Concepts (67% accuracy)
2. Formal Register (71% accuracy)
```

---

## Special Modes

### Story Mode (Serialized Narrative)

**Concept:** Generate an ongoing story where each session is the next chapter.

**Features:**
- Choose genre: Mystery, Romance, Historical Fiction, Sci-Fi, Thriller
- Persistent characters and plot threads
- Cliffhanger endings to drive daily engagement
- Vocabulary naturally integrated into plot progression
- User makes choices that influence story direction

**Example:**
*"Detective Rousseau discovers a mysterious letter in the abandoned château. The letter mentions 'un complot' (a conspiracy) involving the mayor..."*

User continues the story by making dialogue choices or writing what the detective does next, naturally incorporating target vocabulary.

### Theme Weeks

**Pre-built learning paths:**
- "Week in Paris" (travel vocabulary)
- "Dinner Party" (food, hosting, social)
- "Historical France" (1789, Napoleonic era, etc.)
- "Philosophy 101" (abstract thinking)
- "Business French" (professional contexts)

Each theme week has curated vocabulary lists and conversation scenarios.

### Challenge Mode

**High-intensity practice:**
- Time pressure (respond within 60 seconds)
- Higher proportion of new words
- Bonus XP multipliers
- Leaderboard rankings (optional social feature)
- Daily/Weekly challenges

---

## Technical Architecture

### Frontend
**Technology:** React Native (iOS + Android + Web)

**Key Components:**
- Conversation view with rich text rendering
- Word bank with drag-and-drop
- Progress dashboards with animations
- Settings and customization panels

### Backend
**Technology:** Node.js / Python (FastAPI)

**Services:**
- User authentication & profile management
- Session orchestration
- SRS algorithm engine (FSRS implementation)
- Progress tracking & analytics
- Content generation coordination

### AI/LLM Integration
**Provider:** OpenAI GPT-4 or Anthropic Claude

**Prompt Engineering:**
```
System: You are a language learning conversation partner. 
Generate engaging conversations in French that naturally 
incorporate the following target vocabulary: [WORD_LIST]

Requirements:
- Use each target word at least once
- Maintain natural conversation flow
- Topic: {user_selected_topic}
- Difficulty: {calculated_from_user_level}
- Length: Approximately {time_in_minutes * 2.5} exchanges

Context from previous session: {last_session_summary}
```

**Error Detection:**
- LLM-based grammar checking
- Rule-based validation for common errors
- Confidence scoring for corrections

### Database
**Technology:** PostgreSQL

**Schema Overview:**
```sql
Users
├── Profiles (name, level, streak, XP)
├── Vocabulary_Progress (word_id, proficiency_score, last_review)
├── Sessions (date, duration, topic, words_practiced)
├── Conversations (session_id, messages, corrections)
└── Error_Patterns (error_type, word_id, frequency)

Vocabulary
├── Words (id, word, frequency_rank, category)
├── Translations (word_id, language, translation)
└── Example_Sentences (word_id, sentence, context)
```

### SRS Algorithm
**Implementation:** FSRS (Free Spaced Repetition Scheduler)

**Advantages over SM-2:**
- Better long-term retention prediction
- Adapts to individual learning patterns
- Handles irregular review schedules
- Open-source and well-documented

**Integration:**
- Calculate optimal review intervals per word
- Adjust based on error patterns
- Balance load across sessions
- Prioritize high-impact vocabulary

---

## User Experience Flow

### First-Time User Journey

**Day 1: Onboarding**
1. Select target language (French)
2. Quick proficiency assessment (5-min conversation)
   - AI determines baseline level
   - Identifies known vocabulary
3. Set learning goals:
   - Target words per day
   - Available time commitment
   - Primary motivation (travel, work, culture)
4. First guided session:
   - Tutorial tooltips
   - Simplified conversation
   - Encouraging feedback

**Days 2-7: Building Habit**
- Gentle reminders to maintain streak
- Gradually increase difficulty
- Unlock first milestone rewards
- Introduction to different conversation modes

**Week 2+: Full Feature Access**
- Story mode unlocked
- Challenge mode available
- Social features enabled (opt-in)
- Customization options expanded

### Daily Session Flow

```
1. Launch App
   └─→ See streak counter & today's XP goal

2. Start Session
   ├─→ Set duration (10-30 min)
   └─→ Choose topic (or random)

3. Conversation Phase (8-27 min)
   ├─→ AI opens with engaging scenario
   ├─→ User reads, taps unknown words
   ├─→ User responds using word bank
   ├─→ AI naturally continues, recasting errors
   └─→ Cycle repeats 3-8 times

4. Review Phase (2-3 min)
   ├─→ Highlight reel of successes
   ├─→ Error pattern explanation
   └─→ Flashcards for difficult words

5. Session Summary
   └─→ XP earned, streak updated, progress shown

6. Exit
   └─→ Reminder notification set for tomorrow
```

---

## Monetization Strategy

### Freemium Model

**Free Tier:**
- 1 session per day (10 min max)
- Access to 1,000 most common words
- Basic conversation mode only
- Standard analytics

**Premium ($9.99/month or $79.99/year):**
- Unlimited sessions
- Full 5,000 word library
- Story mode + all special modes
- Advanced analytics & insights
- Priority AI response times
- Download conversations for offline review
- Custom vocabulary lists
- Ad-free experience

**Lifetime Option:** $199.99 one-time

### Additional Revenue Streams
- Language packs (Spanish, German, Italian, etc.) - $4.99 each
- Theme week bundles - $2.99 each
- B2B licensing for schools/companies

---

## Success Metrics

### Key Performance Indicators

**Engagement:**
- Daily Active Users (DAU)
- Streak retention (% of users maintaining 7/30/90 day streaks)
- Session completion rate
- Average session duration

**Learning Outcomes:**
- Words mastered per month (per user)
- Accuracy improvement over time
- Retention rate after 30/60/90 days
- User-reported proficiency gains

**Business:**
- Free-to-paid conversion rate (target: 5-8%)
- Monthly Recurring Revenue (MRR)
- Churn rate (target: <5% monthly)
- Customer Lifetime Value (LTV)

**User Satisfaction:**
- App Store ratings (target: 4.5+)
- Net Promoter Score (target: 50+)
- Support ticket volume
- Feature request themes

---

## Development Roadmap

### Phase 1: MVP (3-4 months)
- ✓ Core conversation engine
- ✓ SRS algorithm integration
- ✓ Basic word bank (1,000 words)
- ✓ Simple flashcard review
- ✓ Mobile app (iOS + Android)
- ✓ User authentication & profiles

### Phase 2: Enhancement (2-3 months)
- ✓ Expand to 5,000 words
- ✓ Advanced error detection
- ✓ Progress visualization dashboard
- ✓ Story mode implementation
- ✓ Theme weeks

### Phase 3: Optimization (2-3 months)
- ✓ A/B testing for conversation prompts
- ✓ Performance optimization
- ✓ Advanced analytics
- ✓ Social features (optional leaderboards)
- ✓ Voice input/output

### Phase 4: Expansion (Ongoing)
- ✓ Additional languages
- ✓ Advanced learning modes
- ✓ Web app version
- ✓ API for third-party integrations
- ✓ Community features

---

## Risk Assessment & Mitigation

### Technical Risks

**Risk:** LLM API costs become prohibitive at scale
- **Mitigation:** Implement aggressive prompt optimization, caching of common scenarios, tiered LLM usage (GPT-4 for complex, GPT-3.5 for routine)

**Risk:** Error detection accuracy insufficient
- **Mitigation:** Hybrid approach (rule-based + LLM), continuous training on user feedback, gradual improvement over time

**Risk:** Conversation quality degrades over time
- **Mitigation:** Regular prompt engineering reviews, user feedback loops, A/B testing of conversation strategies

### User Experience Risks

**Risk:** Users find forced vocabulary integration unnatural
- **Mitigation:** Flexible word bank system, allow skipping words occasionally, improve AI prompt engineering for naturalness

**Risk:** Daily commitment is too demanding
- **Mitigation:** Flexible session lengths, "quick review" mode (5 min), pause/resume functionality

**Risk:** Plateau effect after initial progress
- **Mitigation:** Varied conversation modes, story elements, challenge modes, social features for motivation

### Business Risks

**Risk:** Low free-to-paid conversion
- **Mitigation:** Compelling premium features, generous free tier to build habit, clear value demonstration

**Risk:** High churn after initial enthusiasm
- **Mitigation:** Strong onboarding, early wins, streak mechanics, email re-engagement campaigns

---

## Competitive Differentiation

**vs. Duolingo:**
- More contextual learning (vs. isolated sentences)
- Adaptive conversations (vs. fixed exercises)
- Active production focus (vs. mostly recognition)

**vs. Anki:**
- Engaging content (vs. repetitive flashcards)
- Contextual embedding (vs. isolated words)
- Gamified progression (vs. raw efficiency)

**vs. iTalki/Tutors:**
- Always available (vs. scheduling)
- Affordable ($10/mo vs. $20+/hr)
- Systematic SRS integration (vs. ad-hoc learning)

**vs. Babbel/Busuu:**
- AI-generated dynamic content (vs. fixed lessons)
- Personalized difficulty (vs. one-size-fits-all)
- Conversation-first approach (vs. grammar-first)

**Unique Value Proposition:**
*"Learn vocabulary through conversations you actually want to have, with the proven retention of spaced repetition—automatically."*

---

## Future Vision

**Year 1:** Establish as leading conversational vocabulary app for French learners

**Year 2:** Expand to top 5 languages (Spanish, German, Italian, Mandarin)

**Year 3:** Become the standard for contextual vocabulary acquisition across 20+ languages

**Long-term:** Platform for immersive language learning where users progress from vocabulary mastery to full conversational fluency through AI-guided practice

---

## Appendix: Example Session

### User Profile
- **Name:** Sarah
- **Level:** Intermediate (850 words mastered)
- **Today's words due:** 23 review, 6 new

### Session Configuration
- **Duration:** 20 minutes
- **Topic:** "Life in 17th century France"
- **Mode:** Storytelling

### Conversation Excerpt

**AI Opening:**
*"En 1650, la vie à Paris était très différente. Les rues étroites sentaient **les ordures** et **le fumier**. Les **marchands** criaient leurs prix depuis l'aube. Le **roi** Louis XIV n'avait que 12 ans, mais son pouvoir grandissait chaque jour. Vous êtes un **artisan** qui fabrique des **bougies**. Comment commence votre journée ?"*

**Word Bank Suggestions:**
🔴 *se réveiller* (to wake up) [new]
🟡 *allumer* (to light) [review]
🟢 *travailler* (to work) [review]
🔴 *atelier* (workshop) [new]
🟡 *apprenti* (apprentice) [review]
🔴 *cire* (wax) [new]

**User Response:**
*"Je me réveille très tôt, avant le soleil. Je va à mon atelier pour préparer la cire. Mon apprenti arrive à six heures."*

**AI Response (with natural recasting):**
*"Ah oui, tu **vas** à ton atelier si tôt ! C'est admirable. La **cire d'abeille** coûte cher cette année, n'est-ce pas ? Ton apprenti doit être content de **travailler** avec un **maître artisan** comme toi. Est-ce que tu **fabriques** aussi des **chandelles** pour la **noblesse** ?"*

[Conversation continues for 18 more minutes...]

### End-of-Session Summary

**Words Practiced Today:**
- New words learned: 6 (*atelier, cire, noblesse, chandelle, ordures, fumier*)
- Review words used: 17
- Accuracy: 84%

**Errors Corrected:**
- "je va" → "je vais" (verb conjugation)
- Missing articles: 2 instances

**XP Earned:** 285 (+20 streak bonus)
**Level Progress:** 47% toward Level 18

**Next Session:** 24 words due tomorrow
