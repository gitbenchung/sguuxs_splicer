# Week 15
## 2026-12-13 - 2026-12-19
## Work Streams Schedule Week 15
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [X] Administration: Writing

**Status**: Completed

### 2026-12-15
1. Finished!

### 2026-12-14
1. Almost finished.
   - Editing!
   - 
### 2026-12-13
1. Reformatting and editing.
   - Re-zhuzhed/formatted references.
   - On timeline to send report to SNg 2026-12-14 or 2026-12-15!

# Week 14
## 2026-12-06 - 2026-12-13
## Work Streams Schedule Week 14
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Administration: Writing

**Status**: First draft finished!

### 2026-12-10 - 12
1. Powered through writing blitz. First draft written for full report.

> [!IMPORTANT]
> Week 14-related tasks were updated late to GitHub 🙁😿🪊.

### 2026-12-09
1. Family news update. Productivity & focus wane.

### 2026-12-08
1. Quick chat with SNg at Flash Talks RE: current state of tool. Pushed langlit-version to GitHub so changes are visible for SNg to peruse.

### 2026-12-07
1. Met with SNg. Did some print statement debugging.
2. FST analyzer still not functioning. Tested with non-alternating stems to see if part of bug was their random.choice() component. However, not the case. 

### 2026-12-06
1. Drafting/writing.

### 2026-12-05
1. Reacquainting myself with LaTeX. Continued drafting.

# Week 13
## 2026-11-29 - 2026-12-05
## Work Streams Schedule Week 13
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Administration: Writing

**Status**: In progress

### 2026-12-05
1. Reacquainting myself with LaTeX. Continued drafting.
### 2026-12-04
1. Did some/final outlining for report. Woohoo!
   - Committing to doing it in LaTeX ... which is not my strong suit, but this is all about learning, eh?
2. Was able to install pdflatex in WSL for subprocess to work in python in **langlit**. Woohoo!
   - Morphological analyser still does not analyse. But ... the phrase builder works? Hmmm ...
<img width="128" height="110" alt="megan-soo-dog-meme" src=https://media.giphy.com/media/v1.Y2lkPWVjZjA1ZTQ3MXA0cDFpaTBnZjl6ajI1bTZvdW9veHUwMGJ2dzNnYWVhMmRuOHAwNCZlcD12MV9naWZzX3NlYXJjaCZjdD1n/q9ETKoMaBMsNy/giphy.gif />   
     
### 2026-12-03
1. Updated langlit with other test vocabulary.
   - Some diacritics are noticeably a different font in Dictionary section versus Phrase Builder.
     - Believe that in .yaml this can be dealt with.
   - **Note**: variants are listed as separate entries (e.g., *waap* & *waalp* = house). Will need to see these can be conflated or not.
2. Fixed a cluster rule in Python, easy fix. Negative lookahead to prevent voicing in cluster with (sx_). Woohoo!
3. Need to think through how to incorporate stress/deal with H-final words (which mark stress in the orthography). Unique epenthesis rules are also needed (e.g., o-epenthesis.
   - Thinking that since these H-final words tend to be so short anyways (monosyllabic), I can make the phonology sensitive to the root itself? No? Bad idea?
4. Insight through debugging about function in code. For -SX and -ATTR (which I added since I forgot to add it initially in the Series II Inflection ...), I figured out why langlit gets so weird with undoing the last step in the UI.
   - Because there is only one option ... it automatically forces this step, but does so in a way that does not make it very recognisable to the user. However, it is recognisable in the code as an automatic step. There is a ***c*** prompt to allow it. Considering adding -SX and -ATTR into one LEXICON category to prevent this automation.
5. Time-blocked out my schedule to write report: Personal deadline window is Dec 15-17th.
6. Will continue to update weekly updates here, but edit in [langlit](https://github.com/gitbenchung/langlit)
 
### 2026-11-30
1. Heard back from CForbes. Ethics was bumped to leadership, but still waiting to discuss.
   - Will chat with AEdgar shortly to find time for demo.
2. Responded and shared GitHub fork for [langlit](https://github.com/gitbenchung/langlit)
   - Also mentioned hosting flexibility.
   - Waiting to hear back.

# Week 12
## 2026-11-22 - 2026-11-28
## Work Streams Schedule Week 12
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Administration: Writing

**Status**: In progress

### 2026-11-28
1. Rewrote rules for \- & - morphological boundary inclusion.
   - *Weirdly* in some cases, I can't use the backspace because it shows up as the Output?
   - Once a change happens in the pipeline, the morphology erases the boundary, so you have to strategically add it in the replacement so the boundary can be read again later in the code.
   - The colouration is a bit off in identifying the clitic in the UI, but I think that is low-stakes right now for an issue.
2. Moving glottal/irregular root rule is fixed as well as Double I Deletion. It is very simple with the morpheme boundary. Woohoo!
3. Templates are acquired, and outlining for report has commenced.
4. Forked **langlit** to mine (finally). (I think I did this correctly ...) had to remove the lock file. You should be able to access it now too and see what I am working on in real time.
### 2026-11-26
1. Emailed AEdgar and CForbes about time for demo before mid-December.
   - @SNg, let me know if you want to come!
### 2026-11-25
1. Okay, got home and kept playing around with this. Tapping out for the day:
   - Meeting with SNg summary:
     - Some of my macgyvered edge signaling was not working.
       - Switching to **'-'** to mark morpheme boundaries. (Tried using '+' but something in the code does not make '+'s visible it turns out ... must be something in app.
       - **'-'** will be used to signal and retain roots integrity (unless rewritten).
     - Currently rebuilding since the changes caused everything to be buggy. Mostly fixed up the problematic test-cases ('grandmother' and 'woman'). However, unsure if random.choice is working again. Will need to investigate further.
     - Double I Deletion & L-Barred L Deletion Optional Rule were worked through.
       - Currently their rewrites do not crash the dang thing, but have not tested them out just yet. (I am tired today.)
       - Glide Insert rule was rewritten as well.
     - Direction for report
       - Make easily submittable following ethics approval.
       - Base off a UBCWPL template if available.
       - Aim for branding style technical report (i.e., what is it, how does it work, what is the coverage (Lexicon, parts of the tool, etc.), how to use etc.)
     - Will send SNg the error code from Morphological Analyzer so we can see what is up at next meeting.
2. Will email CForbes & AEdgar by end of week to find a demo time before mid-December. Think I will have a workable model by then.
3. I am going to add the tsi langlit somewhere subtle on my Github for you, SNg, to access. I think it is fleshed out enough and will be easier to collaborate on if live somewhere. Will do by weekend (EOD Saturday).
### 2026-11-22
1. Updating some rules. Some quirks persist:
   - For the L-Barred-L Deletion rule: lagyi'il + ł >> lagyi'ił OR lagyi'ił. However, for some reason, output becomes: lagyi'i in cases that it is not lagyi'ił.
     - Affected by Multi-Irregular Root Rule to change i'i vowel & lambda match: random.choice(). Aside from these, nothing else should be flubbing it. Not sure where the deletion is coming into play.
>  
    L-Barred L Deletion Optional Rule
    s= re.sub(r'lł\b', lambda match: random.choice(['lł','ł']), s)

2. Double I Deletion rule remains a challenge.
   - For words like łmkdii, łmkdii + i >> łmkdii + 0. Same should go for words like iłi'i + i >> iłi'i + 0. The current condition sets it to preserve ii at end of word. I am not sure how to specify that ii ***pre-concatenation*** is fine but i+i ***post-concatenation*** results in replacing additional i >> 0.
     - Not sure regex can do it alone. Might need to specify allowable words/roots?
>
    Glide Insert
    s= re.sub(r'(h\b\s*+(?=u)|[aeiouüa̠]+(?=(?<!i)[i]|[u]))', r'\1y',s)
    Double I Deletion
    s= re.sub(r'i+(?=ii\b)', r'', s)

**Note**: Glide Insert Rule was also modified to prevent glide insertion between ii >> *iyi. Theoretically, should not occur. Had iłi'iyi in test parser, but think that was my own typo.

3. Some wins:
   - Fixed weird i'i root rewrite/glottal move rule so it words 100% of the time now.
   - Added DZ Voicing Optional Rule
>   
    DZ Voicing Optional Rule
    s= re.sub(r"((?:(?<=['])|(?<=[iüua̠a]))ts+(?:(?=[mn])|(?=[aeiouüa̠])))", lambda match: random.choice(["ts", "dz"]), s)

    Now works in tandem to make all possible nts'i'its output randomised!

4. Have comparative rule conversation tracking sheet. Can show at meeting 2026-11-25.
   - Rule are easier to condense in Python, but take more time to formulate than in foma.

# Week 11
## 2026-11-15 - 2026-11-21
## Work Streams Schedule Week 11
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Administration: Negotiate feedback from community on TouchCounts

**Status**: Not Started

- [] Testing: Get all tests to pass!

**Status**: Ongoing!

- [] Rewrites: Final fixes

**Status**: Ongoing!

### 2026-11-21
1. Integrated Double Fricative Deletion, L-Barred L Deletion (Optional), SimHiatus, and updated Multi-Irregular Root Rules:
>
    SimHiatus ch/ts/ts' + sm > epenthesis /i/
    s= re.sub(r"(?:(?<=ch|ts)|(?<=ts'))sm\b", r"i\g<0>", s)

>
    Double Fricative Deletion
    s= re.sub(r'([ss])\1', r'\1', s)
    s= re.sub(r"(?:(?<=ch|ts)|(?<=ts'))s\b", r"", s)
    s= re.sub(r'([łł])\1', r'\1', s)

>
    L-Barred L Deletion Optional Rule
    s= re.sub(r'([lł])\1', r'ł?', s)

>
    Multi-Irregular Root Rule
    interrupt_glottal_i1= ["i'i", "ii'", "i'"]
    interrupt_glottal_i2= ["i'i", "i'"]
    s= re.sub(r"i'i(?:(?=[ts]\b.+)|(?=l.+))", lambda match: random.choice(interrupt_glottal_i1), s)
    s= re.sub(r"i'i(?:(?=[ts]\b)|(?=l)+(?=[nm]))", lambda match: random.choice(interrupt_glottal_i2), s)
    interrupt_glottal_a1= ["a'a", "aa'", "a'"]
    interrupt_glottal_a2= ["a'a", "a'"]
    s= re.sub(r"a'a(?=[ḵx̱g̱mtdyẅ]+(?=[suanmł]))", lambda match: random.choice(interrupt_glottal_a2), s)
    s= re.sub(r"a'a((?=[ḵx̱mtdyẅ]+(?=t)))", lambda match: random.choice(interrupt_glottal_a1), s)
    interrupt_glottal_o1= ["o'o", "o'"]
    s= re.sub(r"o'o(?:(?=[nm].+))", lambda match: random.choice(interrupt_glottal_o1), s)

2. Issue with Double I Deletion rule ...
   - Since ii and i can be at word edge, I am not sure a regex can distinguish when ii is acceptable since it's a root versus ii as in i+i, which should be reduced to i+0.
   - Spent a good amount of time fiddling and coming up with squat for this rule.
3. Expanded vocabulary for testing like *łmkdii* to test for Double I Deletion.
4. Considering making ***langlit*** repo on Github soon ...
5. Will continue to add low-hanging fruit rules before meeting 2026-11-25
   - Topics to discuss at meeting:
     - Review stock of current rules / demonstrate optionality
     - Discuss Double I Deletion
     - Discuss Morphological Analyzer
     - Discuss Final Report Writing
       - Possible directions: (a) more user-guide focused; (b) comparative of challenges with old fst vs *langlit*; (c) case-study with interrupting glottal and rendering computationally ...

### 2026-11-19
1. *Some* success with variable output rules.
   - Solution: import random and then use lambda match: random.choice from defined option:
>
    # Multi-Irregular Root Rule
    interrupt_glottal_i1= ["i'i", "ii'", "i'"]
    interrupt_glottal_i2= ["i'i", "i'"]
    s= re.sub(r"i'i(?=ts.+)", lambda match: random.choice(interrupt_glottal_i1), s)
    s= re.sub(r"i'i(?=ts+(?=[nm]))", lambda match: random.choice(interrupt_glottal_i2), s)
    interrupt_glottal_a1= ["a'a", "aa'", "a'"]
    interrupt_glottal_a2= ["a'a", "a'"]
    s= re.sub(r"a'a(?=[ḵx̱g̱]+(?=[suanm]))", lambda match: random.choice(interrupt_glottal_a2), s)
    s= re.sub(r"a'a(?=[ḵx̱]+(?=t).+)", lambda match: random.choice(interrupt_glottal_a1), s)
2. Few issues/considerations:
   - Must ensure that dictionary entry as Phrase Builder does not randomly alternate before concatenation. I think I have overcome this issue.
   - lambda match: random.choice() gives 1 random choice of all options. Unlike fst tests, you don't get all possible options. Instead you can keep rotating through possible ouput. There might be pros for this from a learner's standpoint (i.e., to demonstrate variability of the interrupting glottals ...)
   - Code has to be changed to be sensitive to strings and not phonological categories ... More rewriting is required for these rules than others.
   - Likewise, placement of rules in re.sub() order is currently at end of operations (! *Opposite of fst rules*) 😲 Considering difference in pathway to Output for fst vs **langlit**, this reverse order might be ideal ... It seems harder to preserve/specify root forms from changing in **langlit** than fst, so should save to end/near end?
   - Still need to add interrupting "o'o" >> "o'o" | "o'" option.
   - Still need to add optional "ts" >> "dz" rule that will affect contexts for nts' [ i'i ~ ii' ~ i' ] {ts/dz} ...
   - Still need to change x_ >> k_ rule that will affect some contexts for (+?=[łst]), should also rewrite root V as "a'" ...
   - -SX causes weird loop that means multiple double-clicks to reset/undo last step ... don't know why ... -SX was in general commented out for tests since relates to Verbal Morphology. However, should diagnose bug.
3. Can **langlit** support multiple / full display of potential choices? Different function would be needed, but which? Will discuss with SNg.
4. The Morphological Analyzer has been broken for some time ... I want to investigate at next meeting too. Says lexc file is un-read in Terminal, but shouldn't that be used for Phrase Builder?
5. Will continue to plug away at low hanging rule fruit. Will make spreadsheet for more systematic approach.

### 2026-11-18
1. Fiddling with **langlit** rules for variable output ... no success ...
<img width="128" height="110" alt="megan-soo-dog-meme" src="https://github.com/user-attachments/assets/8f6d3551-d0d6-4c61-96f4-27e8383dc9e6" />

# Week 10
## 2026-11-08 - 2026-11-14
## Work Streams Schedule Week 10
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Testing: Testing of prelim TouchCounts

**Status**:

- [] Rewrites: Fix 3 paradigms

**Status**: Completed

- [] Community contact: Present prelim TouchCounts

**Status**:

### 2026-11-14
1. Expanded on current rules:
>
      # Vowel / Nasal Adjacency Voicing k > g
      s= re.sub(r'(k+(?=[aeioua̱ü$])|k+(?=[nm$]))', r'g',s)
      # Vowel / Nasal Adjacency Voicing p > b
      s= re.sub(r'(p+(?=[aeioua̱ü$])|p+(?=[nm$]))', r'b',s)
      # Vowel / Nasal Adjacency Voicing t > d
      s= re.sub(r'(t+(?=[aeioua̱ü$])|t+(?=[nm$]))', r'd',s)
      # Vowel / Nasal Adjacency Voicing ky > gy
      s= re.sub(r'(ky+(?=[aeioua̱ü$])|ky+(?=[nm$]))', r'gy',s)
      # Vowel / Nasal Adjacency Voicing x_ > g_
      s= re.sub(r'(x̱+(?=[aeioua̱ü$])|x̱+(?=[nm$]))', r'g̱',s)
      # Vowel Adjacency Voicing k_ > g_
      s= re.sub(r'ḵ+(?=[aeioua̱ü$])', r'g̱',s)
      # Vowel Adjacency Voicing kw > gw
      s= re.sub(r'kw+(?=[aeioua̱ü$])', r'gw',s)
      # Epenthesis, Unvoiced Uvular Trigger
      s = re.sub(r'((?<=[x̱])(?=i$))', r'\1a',s)
      # Epenthesis, Voiced Uvular Trigger Diphthongization
      s = re.sub(r'((?<=[g̱x̱])(?=i$)|(?=it$))', r'\1a',s)
      # Double Fricative Deletion
      s= re.sub(r'([ss])\1', r'\1', s)
      s= re.sub(r"(?:(?<=ch|ts)|(?<=ts'))sm\b", r"m", s)
2. Need to be careful for whether ...$ (sensitive at right edge/end of string) or ... \b word boundary. Will discuss with SNg about which is better: being consistent with \b in general or rule-based.
3. Figured out **(?:(?<=ch|ts)|(?<=ts')** allows for multiple environments, conceivably (..., **r"..."**, s) would allow for multiple exponents? variation? like (?:(?=[i'i|ii']|(?=[i']) ... maybe?
   - Will see if it works for root-rewrite rules.
4. Next steps --> Low-hanging rule conversion. Will do next week.
5. Good pace for demo in December!
6. Will discuss report writing with SNg, next meeting (2026-11-25).

### 2026-11-13
1. Meeting with SNg:
   - Steps forward for phonology section. Edits must be done in phonology.py/ import re is inserted after annotations.
   - General rewrite rules in progress:
     - Worked on Glide Insert (Epenthesis); Double Dental Stop Deletion (Deletion); Began Vowel Adjacency Voicing.
2. Relative rule order is defined in fst already (hehehe!). However, rule rewrites mean refresher on regular expressions.
3. Note: some rules have sensitivity to \b or $ for end of word at right-edge. Will need to consider stress assignment too ... since in original fst, $ is used for stress.
### 2026-11-10
1. Word from community partners!
   - Phrase Builder: New look is exciting. AEdgar's priority is to show/when to use the words that appear. How to frame word-building is pedagogical pivot?
     - Responded with built-in sidebar suggestions with for learners & teachers; word-building flow itself allows step-by-step.
   - Interested in demo!
   - TouchCounts: AEdgar is going to record with new mic. Will send to me when ready.
   - Followed up on ethics >> necessary for use of audio. Re-sent research document.

1. Testing with ***langlit***:
   - Played around with Annotation Workbench and Corpus sections. I am not really seeing the point since you manually breakdown everything in the build_corpus.py file. However, that just might be because the fst is underdeveloped ...
     - I think there is a way to feed it raw text that you can *then* analyse ... 
   - Have a better sense of how concatenation is recognised in the tool.
   - Definitely need to add in phonology/ sound changes for things to be robustly tested.
   - Corpus must be reset each time through py command if new content is added.

# Week 09
## 2026-11-01 - 2026-11-07
## Work Streams Schedule Week 09
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [X] Testing: Test 3 paradigms
  
**Status**: Completed

- [X] Rewrite: Fix 3 paradigms
  
**Status**: Completed

- [] Frontend: Revise based on community feedback

**Status**: 

### 2026-11-07
1. Experimenting with fst rules again since stalled on phonology.yaml.
   - Realised that interrupting glottal probably doesn't apply for Vowel tests since 'interruption' doesn't seem to occur if vowel is at word-boundary.
   - Compared data with Sm'algya̱x to come to this conclusion.
   - Revised two paradigms, broke a few, then fixed those. Issue now is rules around overgeneration of forms where phonological environment overlap.
     - Need to specify somehow that root-change does not occur if base-form has *V'V* at end.
2. Error rate down to (n=22)! 2️⃣2️⃣💞
3. Main hurdle is H-deletion now. I am less concerned about overgeneration than undergeneration. Will need to double-check about stress '$' involvement.

### Retroactive progress update:
**Updating retro-deliverables, rolled over from Weeks 06 & 07:**
- [X] Testing: Test 3 paradigms
  
**Status**: Completed

- [X] Testing: Test 3 paradigms
  
**Status**: Completed
### 2026-11-04
1. Reached out to AEdgar and CForbes with updates on (i) fst and (ii) specs for TouchCounts.
   - Suggested meeting in early December for demo/ discuss directions forward.

### Retroactive progress update:
**Updating retro-deliverables, rolled over from Weeks 07 & 08:**
- [] Community contact: Record AEdgar's numbers 🟩

**Status**: In Progress

- [] Community contact: User testing of FST 🟩

**Status**: In Progress  

### 2026-11-03
1. Updated Orthography in ***langlit*** language.yaml:
   - I thi::::ink I filled it out correctly.
   - Nothing broke other than the ' glottal until I switched it to Unicode. It should be an okay workaround since the string is read as "'".
   - Multicharacter graphs with non-special character digraphs, glottals, macrons, special characters, long vowels are defined in **Orthography** section which is separate from the **Phonological Inventory** section?
   - I don't know if I need to redundantly put all consonant_chars in **Orthography** too if they are already in the list in **Phonological Inventory**.
   - Selectively made feature groups based on current rules in original fst.
2. Need help to understand how to integrate Phonology module. Documentation is not clear to me how to write rules in python based on specifications (see, [Custom Phonology Module](https://github.com/haberchr/langlit/blob/main/languages/README.md#7-custom-phonology-module))

# Week 08
## 2026-10-25 - 2026-10-31 🎃🦇👻
## Work Streams Schedule Week 08
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Administration: Upload audio and metadata to NSinclair for integration
  
**Status**:

- [] Testing: Test 3 paradigms
  
**Status**:

- [] Rewrite: Fix 3 paradigms

**Status**:

- [] Frontend: Debugging front-end
  
**Status**: In Progress

- [] Community contact: User testing of FST 🟩

**Status**: In Progress

### 2026-10-31
**Notes on langlit testing:**
1. Tested what happens if I just plug in my existing fst structure to ***langlit*** → No dice. Must be configured to specialisations of directory to work.
2. Able to add in Series II, AgreeingNClitic, and SX clitics to ***langlit*** 😄
   - Annoying formatting for concatenation but works for **Phrase Builder** (without phonology configured yet)
3. Dummy language data still present in builder b/c is hooked up to **Corpus** files that need to be re-written or omitted.
4. **Analyzer** has issues: spans do not generate analysing morphology
5. Does not automatically update in virtual environment. Must be reloaded each time new data are added to fst/lexc.
6. Overall, not terrible result:
   
<br><img width="1550" height="682" alt="image" src="https://github.com/user-attachments/assets/484c61e2-ece7-4a1f-9cd0-56753568f4a5" /></br>


**Next steps for langlit testing:**
1. Figure out something to do with the **Corpus** section.
2. Make phonology module function.
3. Figure out how to make multi-string analysis (if possible) with spaces.
4. Continue debug / make list of needs assistance for SNg. 

### Retroactive progress update:
**Checking off retro-deliverable, rolled over from Week 07:**
- [X] Frontend: Develop front end for deployment – textual enhancement 🟩
  
**Status**: Completed (*langlit* is up and running!)

### 2026-10-29
1. Finally updated worklog for revised schedule and weekly workflow.
### 2026-10-28
1. Met with SNg to debug [linglit](https://github.com/haberchr/langlit). Successfully running virtual environment 🥳
   - **Next steps**
     - Use existing fst in *langlit* with bare-minimum lexicon and affixation to (i) understand how it works with current grammar and (ii) figure out efficacy as UI tool for parser.
     - Reroute directory to run in virtual environment (see [README](https://github.com/haberchr/langlit/blob/main/languages/README.md)).
       
### 2026-10-26
1. Ran tests to just catch up to speed where I was.

# Weeks 06-07 (Rollover to 08)
## ~~2026-10-11 - 2026-10-17~~ / ~~2026-10-18 - 2026-10-20~~
## Actual active workdays: 2026-10-11, 2026-10-21 - 2026-10-24
## Work Streams Schedule Week 06/07 (Rollover to 08)
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).

- [] Administration: Revise REB 🟩
  
**Status**: Incomplete

- [] Administration: Process Angel's number audio
  
**Status**:

- [X] Testing: Test 3 paradigms
  
**Status**: Completed

- [X] Testing: Test 3 paradigms
  
**Status**: Completed

- [] Rewrite: Fix 3 paradigms
  
**Status**:

- [] Rewrite: Fix 3 paradigms
  
**Status**:

- [X] Frontend: Develop front end for deployment – textual enhancement 🟩
  
**Status**: Completed (*langlit* is up and running!)

- [] Frontend: Save FST parses for basic paradigms as backend 🟩
  
**Status**:

- [] Community contact: Record AEdgar's numbers 🟩

**Status**: In Progress

- [] Community contact: Recording other morphological test words with Angel 🟩

**Status**:

### 2026-10-21
1. Met with SNg to discuss revised timeline given health setback.
   - Shifting Weeks 06-07 tasks forward to 08.
   - More heavily weighting cusp weeks 05 and 08 for cumulative marking.
   - Develop front-end for proof-of-concept for community demo as end goal.

### 2026-10-12 - 20
Out of Office following short-term medical leave

### 2026-10-11
1. Worked on H-Deletion rule. Unsuccessful.
   - Know what changes should be made, but root rewrite and epenthesis rules are not working.

# Week 05
## 2026-10-05 - 2026-10-10
## Work Streams Schedule Week 05
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).
- [] Administration: Revise REB 🟩

**Status**: Incomplete

### 2026-10-07
**Post-Meeting Plan**
1. Next steps for [linglit](https://github.com/haberchr/langlit): Use existing fst in *langlit* with bare-minimum lexicon and affixation to (i) understand how it works with current grammar and (ii) figure out efficacy as UI tool for parser.
2. Extended trial-and-error setting up wsl will continue on this next week.
3. SFU server space was accessed, better idea how to use it as hosting space.
4. Will tackle H-deletion rules as next rule-based challenge.
### 2026-10-06
1. Continued playing around with [linglit](https://github.com/haberchr/langlit) ...
   - Challenge is that the lexc files are formatted very differently (e.g., dictionary is combined with categories vs as roots as .csv and then different files for the categories ...)
   - Conversion to this format will be time-consuming, and I am not sure how to layer the different affixes (e.g., suffixes vs clitics) in the fst so that incorrect combinations don't arise OR could be glossed
      - Good question for linglit team! 💭❓🤔
2. But, I think an MVP is very possible with staging on my SFU server space. 

> [!NOTE]
> No progress on REB since I haven't heard back from community partners yet. Need to work on informed consent forms in meantime.

> [!IMPORTANT]
> Have not heard from community partners, but have connected with CForbes a bit. Can ask her for temperature check about workflow and commitments in community.

# Week 04
## 2026-09-30 - 2026-10-4
## Work Streams Schedule Week 04
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).
- [X] Administration: Identify venue for publication

**Status**: Completed

- [X] Testing: Test phi features

**Status**: Completed

- [X] Rewrites: Fix 3 paradigms

**Status**: Completed (fixed like 8+!) 

- [] Frontend: Develop front end for deployment - basic web formatting, audio 🟩

**Status**: Partial

- [] Community contact: Negotiation of server venue 🟩
      
**Status**: 

### 2026-10-04
1. Thinking through, I do not think there any other features I need to specify in the phonology for the parser as is. Ultimately, it is an ongoing process since if something does arise and code starts to break, then I need to return to it. Otherwise, I think I can put a pin in it.
2. Identified two potential journals and one immediate conference (and three far off ones) for research publication/presenation:
   - Potential journals:
     - [Linguistic Issues in Language Technology (LiLT)](https://journals.colorado.edu/index.php/lilt/about)
       - Small journal, but applicable in scope of current work.
     - [Computer Assisted Language Learning](https://www-tandfonline-com.proxy.lib.sfu.ca/journals/ncal20)
       - Larger journal, could address broader CALL efforts for language.
   - Potential conference(s):\
      **Immediate**
     - Canadian Association of Linguistics (CLA) [annual conference 2027](https://cla-acl.ca/congres-annuel-annual-conference.html)
   - Potential conferences:\
      **Far Off**
     - ComputEL-11 (2028) ... wherever that may be (likely coordinated with ACL Conference) ...
     - Language Documentation and Archiving [LD&A 2028](https://langdoc.org/)
     - Society for the Study of the Indigenous Languages of the Americas [SSILA 2028](https://www.ssila.org/en/home) ... wherever that may be ...
       
### 2026-10-03
1. Began playing around with [linglit](https://github.com/haberchr/langlit) to test applicability.
   - As expected, it is a bit more complicated beneath the surface. The grammar will take a bit to integrate into the 'dummy' directory.
   - The repo is cloned locally anyways.
   - Will need assistance on how to make a virtual environment to test functionality/ UI.
   - Should I add to my Github? This cloned repo? I feel **not** since it is barely work-in-progress.

### 2026-10-02
![Alt Text](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExbGV5eHltZHpyaW1tNmN5dnM0dTcwNWNla2xmcWtlY2p1NjE2NXYyeiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3zFcbgHoIXzykQc7vU/giphy.gif)

1. Somewhat solved the interrupting glottal issue! Issue was that roots with interrupting glottals must be dealt with on LHS -> RHS, not LC _ RC!
   - Contexts are highly specialised to environments of given floating glottals. Very loose patterning since some interrupting glottals predict different interruptions (e.g., {a'a} -> [ {a'a} | {aa'} | {a'} ] || _ t vs {a'a} -> [ {a'a} | {a'} ] || _ [ Sonorant | {x_} | {k_} ]
     - Fun fact: this is sort of predicted in the phonology of the language too since some linguists believe a lot of irregularities are simply learned individually by speakers in Maritime Tsimshianic languages based loosely on phonological environments.
   - Issue now is overgeneration of bare root, but raises question as what is acceptable as 'bare root' really?
   - Some overgeneration exists for superficially identical phonological environments with a glottal that does not move.
   - Some vowel tests, need to review to see if paradigm is accurate since in comparison to glottal tests, results still are errors and may not predict accurate expected results.
   - H-deletion with o: *noh* *no* still issue, but think can be adjusted with similar root rewrite rule
2. Error rate down to (n=46)! 🙌📉💞

# Week 03
## 2026-09-22 - 2026-09-26 (Extension to: 2026-09-29 RE: Yom Kippur🕯️📖)

## Work Streams Schedule Week 03
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).
- [X] Administration: Reach out to Nathalie, formalize TouchCounts interest 

**Status**: Completed

- [] Rewrites: Fix glottalisation/incorporating phi features 🟩

**Status**: Partial / Ongoing[^3] 

[^3]: Feature incorporation is for the most part finished. I will update and add more details (as applicable to testing). Main changes were specifying glottalisation as distinct, which I think will serve us well in the future and is key to fixing interrupted glottal rule(s). Otherwise, vowel features were updated too, which support concise feature-based rule-writing.

- [] Frontend: Learning the final server environment
  
**Status**: 

### 2026-09-28
1. Fixed mid-hanging fruit tests and errors.
   - Completed all cluster tests! Woohoo! 🎉
   - H-deletion tests somewhat successful 😕
     - Issues persist: (i) accent is not incorporated yet, so all tests that require marked stress fail DESPITE correct strings and (ii) H-deletion and -t from -3.II is having issues with optional deletion.
   - Error rate now (n=124).
2. Glottal tests now main blocker for development 🎯🧐🧠
> [!Important]
> Traditional rites are being held due to passing in community.

### 2026-09-26
1. Fixed low hanging fruit tests and errors.
   - Some errors were because expected output was incorrect upon review. Testing helped identify where I made errors on some predictable sound changes (i.e., mostly voicing and -sm epenthesis).
   - Except Rules were tested but unsuccessful. Test-case was SX_ cluster that does not harden (i.e., sx̠ -> *sg̠).
   - i-Deletion rule may cause issues in future with interrupted glottals, but will cross that bridge later ...
   - Currently only H-final vowels, interrupting glottals, and SX_ cluster errors persist. 
   - Error rate now (n=131).
2. Draft response to send NSinclair for tomorrow 2026-09-27.
### 2026-09-25
1. Emailed NSinclair for TouchCounts inquiry.
   - Received positive response. App will be on App stores soon too. Can send specs for what to record. Varies by language & regularity.
2. Emailed community partners as check-in RE: research proposal.
   
### 2026-09-23
1. Meeting with SNg
   - Generally successful. Figured some steps for optional glottal rules & glide-insertion.
   - Somehow broke VisualStudiocode, so now cannot test individual paradigms. Need to fix.
   - Pivot to using foma more, but issue persists with [0] no input once load.
2. Updated dictionary with new test words.

> [!TIP]
> Test output problem solved ... after ***three hours*** ...
   
3. Issue with VisualStudiocode was in settings.json "test*.py" was ***test.py**, which made all tests unfindable. Fixed and saved; will monitor and narrow in on this .json of issue continues.
4. Error found in stress marking for 'dahdee', so error rate is now (n=148). GlideInsertion rule is not successful.

# Week 02
## 2026-09-14 - 2026-09-19 
## Work Streams Schedule Week 02
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).
- [] Administration: Submit REB 🟩

**Status**: Partial / Ongoing

- [X] Testing: Identify issues in output formatting

**Status**: Completed / Ongoing

- [] Rewrites: Fix glottalisation/incorporating phi features 🟩

**Status**: Partial / Ongoing

- [] Frontend: Test goodness of fit of identified systems

**Status**: Partial

- [X] Community contact: Orthography: discuss and find way to accommodate variation [^2]
      
**Status**: Completed
[^2]: Orthographic variation was discussed at the initial discussion 2025-08-25 & subsequently via email. Multiple entries will be added as expected Output in the meantime as spelling differences are resolved.

### 2026-09-19
1. Merged DeletePGM & GlottalMove into one rule GlottalMove1, GlottalMove2, etc. respective of vowels (n=4). No change to 163 error rate no matter where they are moved.
   - Confused by this. Parser is working since removing other rules causes massive spike in failures. Something possibly to do with the optionality that makes these rules inconsequential?
2. Debugged parser tests (incorrect syntax in new tests).
   - Error rate now (n=156).
3. Some distinctive features added to phonology rules (nasals, +high, +back, +front, +cg (i.e., glottalised)).
   - Will *slowly* incorporate into rules rewrite. Rather not throw out the baby with bathwater since most of fst works alright. Can discuss workflow later. 
4. Got side tracked from **Test goodness of fit of identified systems** looking out how to do pretty_paradigm fst command. Draft is [uploaded](https://github.com/gitbenchung/sguuxs_splicer/blob/ling_896/src/parser_test_01_LING986.py). Need assistance at certain intervals, but I have the pipeline identified.
5. Haven't heard back from community partners RE: proposal. Will follow up next Tuesday, 2026-09-22.
6. Looked into designated front-end sandbox space using sfu ID.
   - I downloaded the right file manager/file transfer client. Not sure if it was the IT issues last week affected my view and functionality via VPN. Interested in discussing management and deployment at next check-in.
   
### 2026-09-18
1. Adapted pronoun system in full_sgx for be Sgüüx̱s not Gitksan. Less necessary now for nominal morphology, but better consistency in labeled files to have Sgüüx̱s *be* Sgüüx̱s.
2. Rule ranking tests: DeletePGM lower and DZVoicing higher (=163 errors) vs DeletePGM higher and DZVoicing lower (=168 errors).
   - Issues with optional rules, dz-voicing. Need to make specific rules for phonological effects for clusters. 
3. Given how [linglit](https://github.com/haberchr/langlit) is set up: (i) will try to link UI to existing sgx_splicer infrastructure to feed into pipeline to tests (and if that fails (ii) input sgx_splicer test data into cloned *langlit* to try to get UI functional.
   - Other CALL tools not explored genuinely explored yet.

> [!WARNING]
> Need to devote time to make python code for pretty paradigms! Add to docket for next week.

### 2026-09-17
1. Updated 1 misplaced test 'sand fleas' in wrong TestClass.
2. Experimented with rule word order / tried separating moving glottal rule and interrupted vowel deletion into different rules.

### 2026-09-16
1. Completed upload of 19 tests.
   - 5 updated tests (vowels).
   - 14 new tests (plain l, stops, clusters and vowels).
     - Multiple errors mostly with Y-insertion, H-Deletion & potential glottal movement (may not apply when in open syllable, flagged).
   - Multiple glottal entries added. Non-H deleting nouns like *nanah* 'duck' will be excluded from parser for now.
     
### 2026-09-14
1. Connected with MIgnace about research proposal.
2. Research proposal official document sent to KXN community partners for review.
3. Learned that [ComputEL-10](https://computel-workshop.org/computel-10/) has submissions until 2026-10-02 for conference next March 2027.
   - Will discuss with SNg about applicability given our current timelines.
4. Deleted 3 irrelevant cluster tests; updated 16 additional tests.
   - 11 new cluster tests updated/added.
   - 1 plain consonant test added.
   - 4 non-cluster tests updated.

# Week 01
## 2026-09-06 - 2026-09-12 (Extension to: 2026-09-14 RE: Rosh Hashanah 🍎🍯)
## Work Streams Schedule Week 01
> [!NOTE]
> *See course outline for stream completion rubric* (i.e., completion of green cells 🟩 vs others & how they accrue).
- [] Administration: Submit REB 🟩

**Status**: Partial

- [X] Testing: Identify all paradigms and their status 🟩

**Status**: Complete

- [X] Rewrites: Clean existing code base

**Status**: Complete

- [X] Frontend: Research existing CALL repos relevant to morphophonology

**Status**: Complete, literature review (lit review) technically ongoing 📚

- [X] Community contact: Discuss with community partner(s) test cases/ application of FST [^1] 🟩
      
**Status**: Complete

[^1]: Meeting with AEdgar and CForbes took place 2026-08-25 to discuss these topics. Currently research proposal for Stewardship Department is in draft based on this discussion.

### 2026-09-13
1. Initial draft of REB complete.
   - Need to check about Data Security & Confidentiality language with SNG (maybe MIgnace).
   - Need to work on recruitment forms (i.e., informed consent documents).

### 2026-09-11
1. Read 1 CALL article > found useful UI built for fsts with UDUB connections [linglit](https://github.com/haberchr/langlit)!
2. Meeting with SNg. Discussed:
   - 'pretty paradigm' function and end product > added as task.
   - langlit and potential meeting with team RE: functionality and natural language test-cases in October.
   - Ethics application and community partnership agreement timeline.
   - CALL reading task; can be marked as 'completed' as enough has been reviewed to give solid directions, but lit review is ongoing.
3. Personal SFU-secured server space for demo is in works.
   - Downloaded WinSCP; will troubleshoot set-up next week.
   
### 2026-09-10
1. Got response from CForbes on questions. Much guidance.
   - Idea about code to generate 'pretty paradigms' from test results via CForbes.
2. Set of paradigms for testing finalised.
   - Tests to make: 13.
   - Tests to create: 22.
3. Removed non-essential files from repo. Clean existing code base is complete to my satisfaction.
4. Explored possibility for 'pretty paradigm' function in parser.py. Possibly tabulate but also pandas.
   
### 2026-09-09
1. Read four articles in Zotero RE: CALL
   - 15+ articles were added 09-08. 

### 2026-09-08
1. Double-checking existing code-base for redundancies/ ensuring merges are synced for testing.
2. Communication with SNg & MTaboada for worklog.
3. Added status section for worklog.
4. Read three articles in Zotero RE: CALL
   - Planning to add to library Wed-Fri
   - Aim is 20+ articles with 10 total reviewed by Sat
   
### 2026-09-07
1. Went through sound change spreadsheet and recategorised contexts.
   - Sent email to CForbes on missing vocabulary and vowel tests.
2. Made new branch for directed research. Will update this branch during course/ will act as new dev.
