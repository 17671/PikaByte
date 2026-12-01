# Project Log

**Course:** Foundations of Computer Science & AI  
**Team:** PikaByte  
**Selected module:** Hardware, Networks & Behaviorist AI  
**Purpose:** This document is the team's chronological diary. It records progress and completed work. It serves as proof of our workflow and contributions for the project.   
**Repository:** https://github.com/17671/PikaByte  

## Logging Rules

1. **Chronological & Specific:** Record work as it happens. Do not write a massive summary just before the deadline. Do not write entries for empty days. Be specific (e.g., "Drafted Topic 1 CPU analogy" is acceptable; "Worked on hardware" is not).
2. **Required Fields:** Every entry must include:
   - **When?** (Date)
   - **Who?** (Name and role)
   - **What was done?**
   - **What resulted?** (Outcome)
   - **What was learned?** (Insight or difficulty)
   - **What happens next?** (Next tasks and owners)
3. **Evidence Proximity:** Paste screenshots (commits, PRs, outputs).
4. **AI Use:** Document significant AI use in the entry with these subsections:
   - **Tool & Date:** (e.g., DeepSeek, Oct 20)
   - **Purpose:** What you were trying to solve.
   - **Interactions:** Screenshots of the prompt and output.
   - **Verification:** How you checked it (what you accepted/rejected).
5. **Personal Logs:** Personal reflections and individual AI use do **NOT** go here. They must be kept in your own private Word document and submitted separately.

## Log Entries

### Stage 1

#### October 16, 2026

- **When:** October 16, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Created the first `README.md` with the team roster and selected module.
- **What resulted:** Created the first Markdown file of the repo. Filled in the roster and chosen module.
- **What was learned:** Practised markdown syntax. Learned how to create files and commit changes in the repo.
- **What happens next:** Read all the instructions and Write a manual for the team with the basics of workflow.
- **Evidence:** 
![alt text](../assets/project-log-evidence/project-log-evidence-1.png)
- **AI Use:** 
   - **Tool & Date:** DeepSeek, Oct 16
   - **Purpose:** Needed help with comprehending ppt0 and assignment descriptions. Also asked questions regarding GitHub fearures
   - **Interactions:** ![alt text](../assets/project-log-evidence/project-log-evidence-ai-1.png)
   - **Verification:** Checked the main poins in the assignment descriptions.

#### October 17, 2026

- **When:** October 17, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Drafted the team manual (`manual.md`). Created the `assets` folder. Updated README.
- **What resulted:** The initial version of the Team Manual with roles and GitHub workflows. Created the assets folder.
- **What was learned:** Git does not see empty folders. I had to creaete a placeholder file.
- **What happens next:** Finish the manual by adding logging rules and AI usage. Refer to checklist
- **Evidence:** 
  ![alt text](../assets/project-log-evidence/project-log-evidence-2.png)
- **AI Use:** 
   - **Tool & Date:** DeepSeek, Oct 17
   - **Purpose:** Needed help with Markdown syntax.
   - **Interactions:** ![alt text](../assets/project-log-evidence/project-log-evidence-ai-2.png)
   - **Verification:** Tried making tables in the file.

#### October 18, 2026

- **When:** October 18, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Added the initial folder structure, updated the mmanual.
- **What resulted:** The repository structure was set. Manual starts explaining VS Code workflow.
- **What was learned:** Started comprehending new VS Code workflow for a new manual.
- **What happens next:** Prepare for the first team meeting to explain VS Code and the new workflow.
- **Evidence:** 
  ![alt text](../assets/project-log-evidence/project-log-evidence-3.png)
- **AI Use:** 
   - **Tool & Date:** DeepSeek, Oct 18
   - **Purpose:** Read the teacher guide to understand the VS Code workflow and figure out what to do first.
   - **Interactions:** ![alt text](../assets/project-log-evidence/project-log-evidence-ai-3.png)
   - **Verification:** Cross-checked the AI's breakdown of the guide with the actual document.

#### October 19, 2026

- **When:** October 19, 2026
- **Who:** KHO EDUARD (CEO), Solyn, Hamid, Qasem
- **What was done:** Hosted the first team meeting at 24HR Study Point. Explained the VS Code and GitHub branch workflow.
- **What resulted:** Attending members successfully cloned the repository and understood the basic branch workflow.
- **What was learned:** Explaining Git branches and pull requests takes longer than expected.
- **What happens next:** Create tasks.md, explain and start personal logs.
- **Evidence:** 
  ![alt text](../assets/project-log-evidence/project-log-evidence-4.png)

#### October 20, 2026

- **When:** October 20, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Created `tasks.md` with the initial outline of Stage 1 tasks. Updated `README.md` with better structure. Created the first meeting log (`2026.10.19.md`). Updated `manual2.md` with image naming rules and relative path explanations. Reorganized the `/assets/` folder into subfolders (visuals, work-evidence, etc.). Fixed broken image links in the meeting log.
- **What resulted:** The repository was fully organized. All images rendered correctly, and the task list and templates were ready for the team.
- **What was learned:** Learned how to write relative paths.
- **What happens next:** Begin drafting the first topic (Computer Hardware Basics).
- **Evidence:** 
  ![alt text](../assets/project-log-evidence/project-log-evidence-5.png)
- **AI Use:** 
   - **Tool & Date:** DeepSeek, Oct 20
   - **Purpose:** Needed help debugging why images weren't rendering in the VS Code preview and organizing the asset folders to avoid naming redundancy.
   - **Verification:** Fixed the image path. Wrote the new folder structure in the README.

#### October 22, 2026

- **When:** October 22, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Created a draft for the second topic, "An Inside Look at How a Computer Works,". Covered information identification (bits, bytes, ASCII), external and internal components, CPU/memory functions, interrupt handling, bus types, and the step-by-step process of moving data.
- **What resulted:** Pushed the file to GitHub and opened a Pull Request for review.
- **What was learned:** Computers encode all information as binary (0s and 1s); a byte holds 8 bits and ASCII assigns numeric values to characters. I also learned how the CPU, ROM, RAM, and clock interact, and that interrupts are priority messages that override current processes. Throughput depends on architecture, clock cycles, bus size, and processing power.
- **What happens next:** Solgitt (Quality Lead) will review the file by October 24. Once approved.
- **Evidence:** 
  ![alt text](../assets/project-log-evidence/project-log-evidence-6.png)

--- 

### Stage 2

---

#### October 25, 2026

- **When:** October 25, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Created a draft for the third topic, "Motherboards, Memory and Processors," in `/content/chapter-3-motherboards-memory-processors.md`. Covered motherboard structure and components, expansion slots (ISA, PCI, AGP), ports (USB, SCSI, A-D, serial, parallel), power supply and VRMs, chipsets, and the six main types of buses.
- **What resulted:** Pushed the file to GitHub and opened a Pull Request for review.
- **What was learned:** A motherboard is a sandwich of non-conductive outer layers and a conductive inner layer, and its chipset determines whether an instruction or data is retrieved from main memory or cache. Expansion slots and ports link the motherboard to external devices (USB can provide power and notify the OS of status changes). The power supply steps down voltage and converts AC to DC, with VRMs supplying specific voltages. Bus width is measured in bits, and bus speed is measured in MHz.
- **What happens next:** Solgitt (Quality Lead) will review the file by October 27. Once approved, Hamid (Visual Lead) will begin creating diagrams for the motherboard sandwich structure, expansion slots, and bus types.

![alt text](../assets/project-log-evidence/project-log-evidence-7.png)

<br>

- **When:** October 25, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Started working on Chapter 1 (Computer Hardware) and created the first 10 presentation slides using Canva. I read the materials in the `/content/` folder, wrote and simplified the slide text, and designed the layouts, colors, and illustrations. I also used ChatGPT to help adapt the slide designs to fit my text and requested Pokémon-themed illustrations.
- **What resulted:** Successfully completed the first 10 slides and established the foundational design style for Chapter 1 (incorporating Pikachu and the yellow color palette).
- **What was learned:** I deepened my understanding of how computers work (input, processing, output, and storage). I also found that writing short and clear explanations in my own words is harder than expected; I often had to read the source material several times to simplify it without losing the core ideas.
- **What happens next:** Continue working on Chapter 1 by preparing the text and designing the remaining slides.
- **AI Use:** 
  - **Date & Tool:** October 25, 2026 — ChatGPT
  - **Purpose:** To assist with the visual design and layout of the presentation slides.
  
![alt text](../assets/project-log-evidence/project-log-evidence-2-1.png)

#### October 26, 2026

- **When:** October 26, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Held an urgent team meeting at 24HR Study Point regarding the Stage 1 resubmission. Discussed the grading feedback, clarified the `/content/` vs `/study-guide/` folder misunderstanding, and planned the Live Status Report.
- **What resulted:** The team aligned on urgent resubmission tasks and established a timeline. A meeting summary was created.
- **What was learned:** It was challenging to guide the conversation while incorporating everyone's strategic vision, but clear communication resolved the folder misunderstanding.
- **What happens next:** Begin drafting the resubmission files and prepare the presentation script.

![alt text](../assets/meeting-evidence/meeting-2026-10-26.jpg)
![alt text](../assets/project-log-evidence/project-log-evidence-2-2.png)

<br>

- **When:** October 26, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Created 20 additional Canva slides for Chapter 1, covering hardware, software, algorithms, and memory. Wrote and simplified the text, added practice activities, and designed the layouts. Also reviewed a teammate's material and suggested simplifying overly technical explanations (e.g., the keyboard section) for beginners.
- **What resulted:** Completed 20 new slides with visual explanations and activities. Provided actionable feedback to a teammate to improve content clarity.
- **What was learned:** Realized that excessive technical detail can hinder beginner comprehension. Emphasized the importance of using simple, clear language when explaining complex concepts.
- **What happens next:** Continue working on Chapter 1, ensuring the remaining explanations and activities are clear and easy to follow.
- **AI Use:**
  - **Date & Tool:** October 26, 2026 — ChatGPT
  - **Purpose:** To assist with visual designs, illustrations, and slide layouts.
  - **Important Interactions:** Provided my text to ChatGPT and explored different layout ideas for diagrams and activities.
  - **Verification:** Verified all designs against the original `/content/` materials. Manually adjusted layouts in Canva when they were too crowded or unclear.
  - **Outcome and Learning:** ChatGPT helped explore visual ideas, while I prepared the text and edited the final slides. Learned that good design must simplify complicated topics.

![alt text](../assets/project-log-evidence/project-log-evidence-2-3.png)
![alt text](../assets/project-log-evidence/project-log-evidence-2-4.png)

#### October 28, 2026

- **When:** October 28, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Assembled the final ZIP packages for the Stage 1 resubmission. Compiled the `Content_V1.pdf`, wrote the Resubmission Report, and submitted the late assignments to Lexue. Also researched the 30th presentation task and drafted the initial script.
- **What resulted:** The Stage 1 resubmission was successfully uploaded. The presentation script was sent to the team.
- **What was learned:** Compiling files and fixing repository structures takes a massive amount of time. I need to start the packaging process days in advance moving forward.
- **What happens next:** Pivot to the new 8-chapter Stage 2 module outline and begin content creation.

![alt text](../assets/project-log-evidence/project-log-evidence-2-5.png)

<br>

- **When:** October 28, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Reviewed and approved Chapter 3 of the Markdown content. Cross-checked the written text against the source textbook to remove hallucinations and verify facts.
- **What resulted:** Chapters 3 was approved and merged into GitHub.
- **What was learned:** I acknowledged that taking the AI's response at face value is a mistake. AI verification requires strict human oversight to avoid blindly accepting flawed responses.
- **What happens next:** Develop a faster, more structured QA workflow.

#### October 29, 2026

- **When:** October 29, 2026
- **Who:** KHO EDUARD (CEO), MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Collaborated with Alex to restructure the `module-outline.md`. We analyzed the PPT2024 slides together and pivoted the project from the old 7-chapter outline to the new 8-chapter structure. I also deleted the old, outdated Markdown files from the `/content/` folder.
- **What resulted:** The repository outline now perfectly matches the professor's expected scope.
- **What was learned:** Pivoting mid-project is difficult, but strictly following the provided slides is necessary to meet the rubric.
- **What happens next:** Alex will begin rewriting the Markdown chapters, and I will reorganize the task list.

![alt text](../assets/project-log-evidence/project-log-evidence-2-6.png)

#### November 1, 2026

- **When:** November 1, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Created personalized Stage 2 task and explanation files for every individual member containing specific instructions and rubric requirements. Reorganized the `/assets/` folder structure.
- **What resulted:** Every member had a personalized guide, removing ambiguity about what they needed to do for Stage 2.
- **What was learned:** Breaking down a massive assignment into personalized daily tasks is the only way to prevent the team from getting overwhelmed.
- **What happens next:** Monitor progress and begin drafting the content and visual deliverables.

![alt text](../assets/project-log-evidence/project-log-evidence-2-7.png)
![alt text](../assets/project-log-evidence/project-log-evidence-2-8.png)

#### November 2, 2026

- **When:** November 2, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Rewrote Chapter 1.1 (Number Systems). Removed references to octal numbers and simplified the explanation of binary and hexadecimal conversions for beginners.
- **What resulted:** Submitted the revised Chapter 1.1 Markdown via Pull Request.
- **What was learned:** Beginners struggle with base conversions if there isn't a clear, step-by-step worked example.
- **What happens next:** Rewrite Chapter 1.2.

![alt text](../assets/project-log-evidence/project-log-evidence-2-9.png)

<br>

- **When:** November 2, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Watched the "Media Design" and "Content Design" instructional videos on Lexue. Created a multimedia design rules checklist (pyramid principle, subtitle contrast, audio-visual sync) based on my research and previous years' examples.
- **What resulted:** Established clear production guidelines for the video tutorials.
- **What was learned:** People learn much better from a clear human voice paired with simple visuals. Good subtitle contrast is crucial for maintaining attention.
- **What happens next:** Wait for the visual assets (PPTs) so the video production can begin.

<br>

- **When:** November 2, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Checked Topic 1.1 and noticed missing glossary items. I set up a new DeepSeek chat with a strict checklist that marked results with checks, warnings, or an X. I then flagged the missing content directly to Alex.
- **What resulted:** A faster QA workflow was established, and missing rubric items were identified before the deadline.
- **What was learned:** Using a structured AI checklist makes QA checks significantly faster, allowing me to focus only on the flagged issues.
- **What happens next:** Continue reviewing the rest of the Markdown chapters.

#### November 3, 2026

- **When:** November 3, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed Hamid's Study Guide sample and realized it was just pictures of a document, not an editable Word .docx. I corrected his approach, instructing him that the Study Guide must be an editable file. Sent him feedback on WeChat explaining that we need an editable document to properly format the Activity Boxes and Table of Contents.
- **What resulted:** Hamid understood the requirement for an editable document, preventing a major bottleneck later in the week.
- **What was learned:** I cannot assume teammates will automatically produce the correct file formats. I have to explicitly verify the actual files they are sending.
- **What happens next:** Help Hamid build the Word document base to get the Study Guide back on track.

![alt text](../assets/project-log-evidence/project-log-evidence-2-10.png)

<br>

- **When:** November 3, 2026
- **Who:** HAKAMI QASEM (CIO & Content Lead Helper)
- **What was done:** Qasem wrote the Markdown content for Chapters 3.1 and 3.3, submitting PRs for review.
- **What resulted:** Markdown PRs for Chapters 3.1 and 3.3 were opened.
- **What was learned:** None
- **What happens next:** Step in to build the Study Guide Word template and finalize the Markdown files.

#### November 4, 2026

- **When:** November 4, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Built the base template for the Study Guide in Microsoft Word. I fully formatted Module 1 (Hardware) myself and set up the overarching headers, column structures, and styled Activity Boxes across the entire book.
- **What resulted:** A functional Word template was uploaded for Hamid. 
- **What was learned:** Stepping in to do the heavy lifting is sometimes necessary when a teammate is blocked. Setting up the Lexue thread forced me to clearly articulate our project's scope.
- **What happens next:** Hamid will use my template to rush the formatting of Modules 2 and 3.

![alt text](../assets/project-log-evidence/project-log-evidence-2-11.png)

<br>

- **When:** November 4, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** I created and published the official Lexue Learning Center thread.
- **What resulted:** The Lexue thread was published with our module introduction and resource directory.
- **What was learned:** Setting up the Lexue thread was a horrible experience. Its editor obeys no logic.
- **What happens next:** The thread will be updated with everything our team creates.

![alt text](../assets/project-log-evidence/project-log-evidence-2-12.png)

<br>

- **When:** November 4, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Authored Chapter 3.2 (RL Algorithms and MDPs). I explained Q-Learning conceptually as a "lookup table" without using any math equations, per our scope boundaries.
- **What resulted:** Submitted Chapter 3.2 Markdown via Pull Request.
- **What was learned:** Avoiding math in AI chapters is hard, but using analogies like a "cheat sheet" for Q-Learning works well.
- **What happens next:** Write the final chapter.

![alt text](../assets/project-log-evidence/project-log-evidence-2-13.png)

<br>

- **When:** November 4, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Authored Chapter 3.4 (AI Challenges and Limitations). Covered reward design issues, safety, and explainability.
- **What resulted:** Submitted Chapter 3.4 Markdown via Pull Request. All Markdown content for the entire module is now drafted.
- **What was learned:** AI limitations are a broad topic, so I had to carefully filter to keep it relevant to Behaviorist AI.
- **What happens next:** Draft the Test Bank and Question Bank.

<br>

- **When:** November 4, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead), KHO EDUARD (CEO)
- **What was done:** Created the initial design outline for the Study Guide. Eduard reviewed it and corrected my approach, instructing me to build it as a fully editable Microsoft Word .docx file rather than just static images.
- **What resulted:** Pivoted the Study Guide approach to an editable document, preventing a major formatting bottleneck later on.
- **What was learned:** Static images are useless for a collaborative textbook; everything must be built in editable formats to allow for final tweaks.
- **What happens next:** Begin formatting the chapters into the new Word template.

![alt text](../assets/project-log-evidence/project-log-evidence-2-14.png)
![alt text](../assets/project-log-evidence/project-log-evidence-2-15.png)

<br>

- **When:** November 4, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Spent the day writing detailed Presenter Notes for every slide in Chapters 1 and 2. I focused on including useful explanations, analogies, and examples so that any teammate could pick up the deck and teach the material without just reading the screen.
- **What resulted:** Comprehensive Presenter Notes were completed for both slide decks.
- **What was learned:** Writing Presenter Notes is just as important as designing the slides. It forces you to think about the pacing, the transitions, and the exact words the presenter needs to use.
- **What happens next:** Add interactive practice activities to the slides.

#### November 5, 2026

- **When:** November 5, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Updated tasks.md on GitHub with all Stage 2 and Live Mini Lecture tasks.
- **What resulted:** The team roadmap was updated.
- **What was learned:** tasks.md feels so useless. The team is having a lot of difficulties using it. Writing tasks on wechat and sending everything to each member personally works much better.
- **What happens next:** 

![alt text](../assets/project-log-evidence/project-log-evidence-2-16.png)

<br>

- **When:** November 5, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Drafted the full 8-minute outline and script for the HW7 Mini Lecture ("Why are GPUs useful for AI?"), including the prediction activity.
- **What resulted:** The first draft of the Mini Lecture was ready. Module formatting was progressing.
- **What was learned:** Drafting an 8-minute live lecture requires careful pacing to ensure the audience can actually follow the math activity.
- **What happens next:** Discuss the HW7 topic with the professor to ensure it's approved.

![alt text](../assets/project-log-evidence/project-log-evidence-2-17.png)

<br>

- **When:** November 5, 2026
- **Who:** HAKAMI QASEM (CIO), MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Collaborated to draft the Test Bank questions (True/False, Multiple Choice, Open-Ended) in Markdown format for the completed chapters.
- **What resulted:** A raw pool of questions was created, ensuring the Open-Ended questions required paragraph-length reasoning.
- **What was learned:** Creating plausible MultipleChoice distractors is the most time-consuming part of drafting a Test Bank.
- **What happens next:** Compile all test banks into one document.

<br>

- **When:** November 5, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Created interactive practice activities for the PPTs and designed separate answer slides. I also created diagrams and illustrations to support the text, ensuring the font sizes were large enough (28pt+) to be read from the back of a classroom.
- **What resulted:** The slide decks for Chapter 1 and Chapter 2 were fully completed in Canva.
- **What was learned:** Creating interactive activities requires careful phrasing so beginners can actually follow them.
- **What happens next:** Export the Canva files to PowerPoint and check the formatting.

![alt text](../assets/project-log-evidence/project-log-evidence-2-18.png)
![alt text](../assets/project-log-evidence/project-log-evidence-2-19.png)

<br>

- **When:** November 5, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Finished reviewing all remaining Markdown PRs and merged them. Then, reviewed the finished Chapter 1 PPT and the Video Script using a Text-to-Speech bot to check audio-visual synchronization.
- **What resulted:** All Markdowns were finalized and merged. The visual and audio deliverables were approved.
- **What was learned:** Using TTS tools makes checking video scripts and slide pacing much faster and helps catch pacing issues.
- **What happens next:** Wait for the final Test Bank and Study Guide drafts for final QA.

<br>

- **When:** November 5, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Worked on the Study Guide Word document. Since Eduard had already formatted Module 1 (Hardware) and set up the overall headers and column structure across the book, I rushed to format Module 2 (Networks) and Module 3 (AI). Due to time constraints, the AI chapters were pasted as raw text.
- **What resulted:** The Study Guide .docx was fully assembled with the first two modules formatted, and the final module populated.
- **What was learned:** Formatting an entire textbook takes an immense amount of time. Dividing the modules allowed us to meet the deadline, even if the final module lacked heavy styling.
- **What happens next:** Draft the chapter glossaries and combine them.

<br>

- **When:** November 5, 2026
- **Who:** HAKAMI QASEM (CIO)
- **What was done:** Drafted the Test Bank questions (True/False, Multiple Choice, Open-Ended) for the completed chapters in Markdown format. Ensured the Open-Ended questions required 100+ words of reasoning.
- **What resulted:** Created a raw pool of questions for the team to review.
- **What was learned:** Creating plausible Multiple Choice distractors is the most time-consuming part. The wrong answers need to sound believable so the test actually tests understanding.
- **What happens next:** Combine all chapters into the final Test Bank format.

<br>

- **When:** November 5, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Received the finalized Canva PPT slides from Alina. I then started writing the video scripts based directly on these slides. I used the required structure (Opening Hook, Learning Promise, Demonstration, Learning Check) and used DeepSeek to help draft the baseline narration. I manually edited the script to ensure it sounded conversational and didn't just read the slides.
- **What resulted:** Complete narration scripts were drafted and matched to the visual slides.
- **What was learned:** Writing the script based on the finished slides ensures the narration matches exactly what the audience will see. AI is helpful for the baseline, but human editing is required for natural pacing.
- **What happens next:** Record the voiceover narration.

#### November 6, 2026

- **When:** November 6, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Discussed the HW7 topic with the professor for approval. Officially signed the team up on the Mini-Lecture-Topic-Signup.xlsx Excel sheet. Prepared every single document for the Stage 2 submission.
- **What resulted:** The HW7 topic was officially secured. All Stage 2 files were packaged and organized into the final ZIP folders.
- **What was learned:** Consulting the professor ensures our scope matches his expectations. The packaging phase always takes longer than expected and requires meticulous checking.
- **What happens next:** Upload Stage 2 to Lexue.

<br>

- **When:** November 6, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Helped Alina finalize the Chapter 2 PPT slides. I reviewed the text on her slides to ensure it accurately matched the Network Basics content we had written, and made sure the speaker notes were clear. Also performed a final scan of all Markdown files for broken image links.
- **What resulted:** The Chapter 2 PPT was finalized, and the Markdown content was ready for the Study Guide.
- **What was learned:** Slides and Markdown must be perfectly aligned. Assisting the visual leads ensures the PPT doesn't drift away from the textbook content.
- **What happens next:** Standby for any last-minute text edits.

![alt text](../assets/project-log-evidence/project-log-evidence-2-20.png)
![alt text](../assets/project-log-evidence/project-log-evidence-2-21.png)
![alt text](../assets/project-log-evidence/project-log-evidence-2-22.png)

<br>

- **When:** November 6, 2026
- **Who:** HAKAMI QASEM (CIO)
- **What was done:** Consolidated the individual chapter test banks into one combined PikaByte_TestBank_V1.docx document. Created a submission checklist to ensure nothing was missed, and drafted the chapter glossaries.
- **What resulted:** The combined Test Bank was completed, the checklist was handed to the CEO, and the glossaries were drafted.
- **What was learned:** Organizing the combined document highlighted the need for consistent formatting across all chapters.
- **What happens next:** Combine all glossaries into a Mega Glossary.

<br>

- **When:** November 6, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Formatted the Hardware and Networks chapters in the Study Guide Word document. Pasted the remaining AI chapters as raw text due to time constraints.
- **What resulted:** The Study Guide .docx was fully assembled (though only partially formatted). Chapter glossaries were drafted.
- **What was learned:** Formatting a large Word document takes significantly longer than expected, necessitating the decision to paste the later chapters to meet the deadline.
- **What happens next:** Finalize the Mega Glossary.

<br>

- **When:** November 6, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Exported the Canva presentations to PowerPoint (.pptx). I noticed that many text boxes and elements had shifted out of place during the export. I spent time manually checking and correcting the formatting of both presentations in PowerPoint to ensure they looked exactly as intended.
- **What resulted:** Both PPTX files were fully aligned and visually accurate. I also reviewed teammates' explanations in the content folder and suggested simplifying parts that were too complicated.
- **What was learned:** Canva and PowerPoint do not translate perfectly. Exporting always requires a manual formatting check.
- **What happens next:** Upload the final .pptx files to GitHub.

![alt text](../assets/project-log-evidence/project-log-evidence-2-23.png)

<br>

- **When:** November 6, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Recorded the voiceover narration using the finalized scripts. Focused on strong vocal energy and leaving natural pauses for the "Learning Check" moments. Then, I edited the video tutorials by syncing the recorded audio with Alina's slides, and added subtitles.
- **What resulted:** The first drafts of the video tutorials were assembled.
- **What was learned:** Recording the audio separately makes it much easier to control the pacing and edit out mistakes compared to recording live.
- **What happens next:** Export, compress, and review the final videos.

#### November 7, 2026

- **When:** November 7, 2026
- **Who:** HAKAMI QASEM (CIO)
- **What was done:** Combined all individual chapter glossaries into one comprehensive document and alphabetized all terms to create a single, easy-to-use Mega Glossary.
- **What resulted:** A final, alphabetized A-Z Mega Glossary containing key terms from all chapters was created.
- **What was learned:** Building the Mega Glossary showed me how much the team has learned, but it also revealed that we sometimes used different terms to describe the same thing. I had to standardize them manually.
- **What happens next:** Submit the final files to Eduard for the ZIP package.

![alt text](../assets/project-log-evidence/project-log-evidence-2-24.png)

<br>

- **When:** November 7, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Uploaded the final Chapter 1 and Chapter 2 .pptx files to the /slides/ folder in the team repository using VS Code and Git.
- **What resulted:** The slide decks are now officially in the repository and ready for submission.
- **What was learned:** Learned how to use Git to commit and push binary files without breaking the repository.
- **What happens next:** Wait for the team to merge the final Stage 2 branch.

![alt text](../assets/project-log-evidence/project-log-evidence-2-25.png)

<br>

- **When:** November 7, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Exported and compressed the first 5 final video tutorials to MP4 format. Checked the file sizes to ensure they were well under the 250 MB limit. I also compiled the Video Tutorial Guide PDF, which included the final scripts, durations, learning goals, and prerequisites for these 5 videos.
- **What resulted:** 5 high-quality MP4 files and the Video Guide PDF were completed.
- **What was learned:** Compressing the video properly is essential. It keeps the file size manageable for Lexue while preserving the readability of the on-screen text.
- **What happens next:** Hand off the files to the CEO for submission.

<br>

- **When:** November 7, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Submitted all Stage 2 deliverables (Study Guide, Test Bank, PPT Slides, Video Tutorials) to Lexue before the deadline.
- **What resulted:** The Stage 2 deadline was met successfully and all files were uploaded to the designated assignment area.
- **What was learned:** The final submission process requires constant vigilance and clear communication across the whole team to ensure no files are missed.
- **What happens next:** Shift focus entirely to rehearsing the Live Mini Lecture (HW7)

### Stage 3

#### November 11, 2026

- **When:** November 11, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed Luna's video guide submission and noticed the beginning of each video was missing title pages, learning goals, and outcomes. Messaged her to fix this based on the assignment rubric. Also updated the live mini-lecture outline using the professor's feedback and sent the full package (script, visuals, activities) to Solyn to start preparing.
- **What resulted:** Luna fixed the video guide, preventing point deductions. Solyn received a complete outline to begin rehearsing the mini-lecture.
- **What was learned:** None.
- **What happens next:** Finalize the Stage 2 video and mini-lecture packages.

#### November 12, 2026

- **When:** November 12, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Received finished `.mov` files and scripts from Luna. Converted all files to `.mp4`, compiled the `Pikabyte_Stage2_VideoGuide` document (writing all descriptions, chapter overviews, and learning goals), and renamed the files correctly. Submitted the complete Stage 2 video assignment.
- **What resulted:** The Stage 2 video assignment was finalized and submitted on time.
- **What was learned:** None.
- **What happens next:** Shift focus to the live mini-lecture and peer review.
- **AI Use:** Used ChatGPT to format video descriptions. Manually reviewed outputs against original scripts.

![alt text](../assets/project-log-evidence/project-log-evidence-3-1.png)

#### November 13, 2026

- **When:** November 13, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Received Solyn's PPT and finalized all files for the live mini-lecture submission. Helped Solyn and Alex conduct the live mini-lecture in class. Provided the USB drive at the last moment. Submitted the assignment to Lexue.
- **What resulted:** The live mini-lecture was successfully delivered.
- **What was learned:** None.
- **What happens next:** Prepare the Peer Review assignment.

![alt text](../assets/project-log-evidence/project-log-evidence-3-2.png)

<br>

- **When:** November 13, 2026
- **Who:** 梁启德 (Quality Lead), MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Created the PPT for the live mini-lecture and memorized the script. Presented the live mini-lecture in class alongside Alex.
- **What resulted:** The live mini-lecture was successfully delivered to the class.
- **What was learned:** None.
- **What happens next:** Begin the Stage 3 assignment preparation.
- **AI Use:** None.

#### November 14, 2026

- **When:** November 14, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Studied outstanding peer review files from previous years. Leanred all the rules and criteria for peer review. Created personalized task files with concise rule list, simplified tasks, follow-up steps, and example of finished work. Created empty templates for each deliverable. Collected all the works of other teams form respective learning center threads. Distriuted all the files members may need for peer review assignment.
- **What resulted:** A robust peer review template was ready. Everything necessary for all team members to properly understand the work was done. All necessary files were found and distributed.
- **What was learned:** None.
- **What happens next:** Wait for members to finish their parts and combine everything into a peer review submission.
- **AI Use:** Used ChatGPT to help write the concise messages and grading instructions. 

![alt text](../assets/project-log-evidence/project-log-evidence-3-3-1.png)

![alt text](../assets/project-log-evidence/project-log-evidence-3-3-2.png)

![alt text](../assets/project-log-evidence/project-log-evidence-3-3-3.png)

<br>

- **When:** November 14, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Restructured the repository to track versions (V1.0, V2.0, V3.0) easier. Renamed folders. updated README.md with better navigation and clear repo structure. Prepared files for stage 3 for Alex.
- **What resulted:** Repository reogranized. README.md updaed. module-outline.md updated.  
- **What was learned:** None.
- **What happens next:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-4.png)

<br>

- **When:** November 14, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** STogether with Alex, renamed the repository from `Best-ever` to `PikaByte`. Due to that had to fix a lot of links across the repository and the learning center.
- **What resulted:** The name of the repositry finally mathces that of the team. All links still work.
- **What was learned:** None.
- **What happens next:** None.

#### November 15, 2026

- **When:** November 15, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Updated the Learning Center with the new repository links.
- **What resulted:** Proper links can now be found in the Learning Center.
- **What was learned:** None.
- **What happens next:** Collect filled templates by Nov 17.

![alt text](../assets/project-log-evidence/project-log-evidence-3-5.png)

<br>

- **When:** November 15, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Updated the Learning Center thread with a new entry containing our live mini-lecture materials, presented topic, and presenter names.
- **What resulted:** Classmates and the professor could access the mini-lecture details.
- **What was learned:** None.
- **What happens next:** Focus on the Peer Review assignment.

![alt text](../assets/project-log-evidence/project-log-evidence-3-6.png)

#### November 16, 2026

- **When:** November 16, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Read the CEO's peer review instructions and the grading rubric. Watched the Video Tutorials submitted by Team Alexandria from beginning to end, taking notes on audio quality, pacing, subtitle accuracy, and missing learning prompts.
- **What resulted:** Collected evidence and timestamps for the review.
- **What was learned:** None.
- **What happens next:** Fill out the peer review template with the findings.
- **AI Use:** None.

<br>

- **When:** November 16, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Read the CEO's peer review instructions and grading rubric. Reviewed the Study Guide and Test Bank of Team Alexandria, checking for required structure, glossary, references, and Test Bank accuracy.
- **What resulted:** Collected screenshots and comments for the peer review template.
- **What was learned:** None.
- **What happens next:** Fill out the peer review template.
- **AI Use:** None.

<br>

- **When:** November 16, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Read the CEO's peer review instructions and grading rubric. Reviewed the Study Guide and Test Bank of Team Infihhnite, checking for structure, accuracy, and Test Bank question quality.
- **What resulted:** Collected screenshots and comments for the peer review template.
- **What was learned:** None.
- **What happens next:** Fill out the peer review template.
- **AI Use:** None.

<br>

- **When:** November 16, 2026
- **Who:** HAKAMI QASEM (CIO)
- **What was done:** Read the CEO's peer review instructions and grading rubric. Opened the PPT Slides of Team Alexandria in slideshow mode and checked readability, font sizes, presenter notes, and engagement activities.
- **What resulted:** Collected screenshots of specific issues for the peer review.
- **What was learned:** None.
- **What happens next:** Fill out the peer review template.
- **AI Use:** None.

<br>

- **When:** November 16, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Read the CEO's peer review instructions and grading rubric. Reviewed the PPT Slides of Team Infihhnite, checking readability, visual design, and presenter notes.
- **What resulted:** Collected screenshots of specific issues for the peer review.
- **What was learned:** None.
- **What happens next:** Fill out the peer review template.
- **AI Use:** None.

<br>

- **When:** November 16, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Read the CEO's peer review instructions and grading rubric. Watched the Video Tutorials of Team Infihhnite, checking audio levels, narration quality, and subtitle accuracy.
- **What resulted:** Collected timestamps and notes for the peer review.
- **What was learned:** None.
- **What happens next:** Fill out the peer review template.
- **AI Use:** None.

#### November 17, 2026

- **When:** November 17, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Filled out the peer review template for Team Alexandria's Video Tutorials, including screenshots and timestamped comments. Sent the completed template back to the CEO.
- **What resulted:** My peer review section was completed and submitted to the CEO.
- **What was learned:** None.
- **What happens next:** Focus on the Stage 3 video revisions.
- **AI Use:** None.

<br>

- **When:** November 17, 2026
- **Who:** All Team Members (Alex, Solyn, Qasem, Alina, Hamid)
- **What was done:** Completed their assigned peer review templates (Study Guides, PPT Slides, or Video Tutorials for their assigned team) with screenshots and comments, and submitted them back to the CEO.
- **What resulted:** All peer review sections were handed in for the final submission.
- **What was learned:** None.
- **What happens next:** Begin Stage 3 deliverable revisions.
- **AI Use:** None.

#### November 18, 2026

- **When:** November 18, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Received members' filled templates late with incorrect formatting. Had to manually reformat and fix all submissions to ensure they matched the rubric. Submitted the Peer Review assignment to Lexue.
- **What resulted:** The Peer Review assignment was submitted by the deadline.
- **What was learned:** None.
- **What happens next:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-7.png)

<br>

- **When:** November 18, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Updated Learning Center with Peer Review assignment.
- **What resulted:** Classmates now can access our peer review file.
- **What was learned:** None.
- **What happens next:** Prepare for Stage 3 deliverables.

![alt text](../assets/project-log-evidence/project-log-evidence-3-8.png)

<br>

- **When:** November 18, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Replied to threads of teams we reviewed.
- **What resulted:** Other teams now can easily find the peer review files for stage 3.
- **What was learned:** None.
- **What happens next:** Prepare for Stage 3 deliverables.

![alt text](../assets/project-log-evidence/project-log-evidence-3-9.png)


#### November 18, 2026

- **When:** November 18, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Migrated and formatted Stage 2 project logs into the repository according to the standardized format.
- **What resulted:** All Stage 2 logs were properly stored.
- **What was learned:** None.
- **What happens next:** Plan Stage 3 tasks.

#### November 21, 2026

- **When:** November 21, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Read all Stage 3 assignments and assigned tasks to the team. Gave them a list of major drawbacks and peer review feedback to fix. Set Solyn as the final showcase lead. Consulted Hamid on improving the Study Guide covers. Instructed Alex on how to fix Markdown files in the new repo structure. Reminded everyone to update their personal logs. Explained Luna, Alex, Alina and Hamid what is improvement summary. Created templates of improvement summary file for everyone.
- **What resulted:** Personalized tasks were distributed. Team was aligned on Stage 3 goals. Clear plans for covers and Markdown fixes.
- **What was learned:** None.
- **What happens next:** Wait for teacher's feeback. Begin fixing deliverables based on peer feedback.

![alt text](../assets/project-log-evidence/project-log-evidence-3-10.png)

#### November 22, 2026

- **When:** November 22, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Fixed the formatting of all members' personal logs and instructed everyone to follow the new standardized template. Explained to everyone the final essay at the end of personal logs and its criteria.
- **What resulted:** All personal logs were consistent and met submission requirements.
- **What was learned:** None.
- **What happens next:** Update project logs and tasks.md.

<br>

- **When:** November 22, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Reviewed the feedback and instructions for the Stage 3 assignments. Started studying the assignment descriptions and requirements.
- **What resulted:** Had a clear understanding of the Stage 3 tasks and requirements.
- **What was learned:** None.
- **What happens next:** Create the outline for the Project Showcase.
- **AI Use:** None.

#### November 23, 2026

- **When:** November 23, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Updated the `tasks.md` with all Stage 3 tasks, statuses, and dependencies.
- **What resulted:** Project tracking was fully up to date.
- **What was learned:** None.
- **What happens next:** Submit Stage 3 deliverables.

#### November 24, 2026

- **When:** November 24, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Reviewed the peer review feedback and the professor's general feedback. Remade the last PPT presentation based on these suggestions. Fixed all formatting problems and adjusted the layouts to match the rubric requirements.
- **What resulted:** The last PPT was completely remade with fixed formatting and better alignment with the feedback.
- **What was learned:** None.
- **What happens next:** Combine all the PPTs into one file.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-22.png)

<br>

- **When:** November 24, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Combined all three separate PPT files into one single final presentation document. Ensured that the layouts were consistent across all the merged chapters.
- **What resulted:** A single, unified PPT file was created for final submission.
- **What was learned:** None.
- **What happens next:** Create the PPT for the Project Showcase.
- **AI Use:** None.

<br>

- **When:** November 24, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Created the outline and the PPT for the Project Showcase presentation.
- **What resulted:** A complete outline and PPT for the Project Showcase were ready.
- **What was learned:** None.
- **What happens next:** Coordinate with Alina and Luna.
- **AI Use:** None.

<br>

- **When:** November 24, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Reviewed the feedback from peer reviews and the CEO regarding the Study Guide. Started overhauling the overall design of the document. Redesigned and changed the covers for all modules to improve the visual identity.
- **What resulted:** The initial design overhaul was started, and new covers were created.
- **What was learned:** None.
- **What happens next:** Finish the decorations and visual formatting across the chapters.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-18.png)

<br>

- **When:** November 24, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Continued working on the Study Guide design. Finished adding the decorations and finalized the visual elements across the chapters. Fixed various formatting and layout inconsistencies in the document.
- **What resulted:** The visual design and decorations of the Study Guide were fully completed.
- **What was learned:** None.
- **What happens next:** Final review of the Study Guide document.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-19.png)

#### November 25, 2026

- **When:** November 25, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Read the CEO's instructions, the peer reviews, and the professor's general feedback. Started fixing the first video tutorial based on the identified issues.
- **What resulted:** Began the revision of Video 1.
- **What was learned:** None.
- **What happens next:** Finish trimming the first video and update the Video Guide.
- **AI Use:** None.

<br>

- **When:** November 25, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Asked Alina to redesign the Project Showcase PPT in the team's visual style. Asked Luna to create the video based on the finalized PPT.
- **What resulted:** The PPT and video tasks were delegated to the appropriate team members.
- **What was learned:** None.
- **What happens next:** Wait for the final video to be completed.
- **AI Use:** None.

#### November 26, 2026

- **When:** November 26, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed the teacher's general feedback, personal feedback, and the peer reviews. Improved the Test Bank by adding more questions, improving visuals, adding navigation, and organizing questions by chapter.
- **What resulted:** The Test Bank was significantly improved.
- **What was learned:** None.
- **What happens next:** Submit the final Markdown assignment.

![alt text](../assets/project-log-evidence/project-log-evidence-3-11-1.png)

![alt text](../assets/project-log-evidence/project-log-evidence-3-11-2.png)

#### November 27, 2026

- **When:** November 27, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Read the CEO's instructions, the peer reviews, and the professor's general feedback. Reviewed all the requested changes that needed to be made to the Markdown files. Started inserting images and adding descriptions in the beggining of each chapter
- **What resulted:** A clear list of all the updates and fixes required for the Markdown content.
- **What was learned:** None.
- **What happens next:** Finish adding images. Upload the images and start adding the glossaries.
- **AI Use:** None.

<br>

- **When:** November 27, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Fixed the numbering of the chapters across all Markdown documents. Added prerequisites sections to the beginning of the Markdown files.
- **What resulted:** The Markdown files had correct chapter structures and clear prerequisites for the readers.
- **What was learned:** None.
- **What happens next:** Upload the images and start adding the glossaries.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-16.png)

<br>

- **When:** November 27, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Finished editing the first video tutorial. It is now 9:55 long, which meets the 10-minute limit. Updated the Video Guide with the new scripts.
- **What resulted:** The first video was finalized and the Video Guide was updated.
- **What was learned:** None.
- **What happens next:** Create the Project Showcase video.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-17.png)

<br>

- **When:** November 27, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Rerecorded the last video tutorial using the new PPT since the old PPT was obsolete.
- **What resulted:** A new video based on the updated PPT was recorded.
- **What was learned:** None.
- **What happens next:** Create the Project Showcase video.
- **AI Use:** None.

<br>

- **When:** November 27, 2026
- **Who:** HAKAMI QASEM (CIO)
- **What was done:** Helped Alex with remaking the Markdown content. Reviewed the peer reviews and the CEO's instructions, then worked together with Alex to update the Markdown files.
- **What resulted:** The Markdown files were updated with the necessary fixes.
- **What was learned:** None.
- **What happens next:** Add glossaries and Test Bank questions to the chapters.
- **AI Use:** None.

#### November 28, 2026

- **When:** November 28, 2026
- **Who:** HAKAMI QASEM (CIO)
- **What was done:** Added the glossaries and Test Bank questions to the end of each chapter in the Markdown files. Helped finalize all remaining content updates.
- **What resulted:** All Markdown files had their glossaries and Test Bank sections added, and the content was fully finalized.
- **What was learned:** None.
- **What happens next:** Prepare for final exams.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-24.png)


<br>

- **When:** November 28, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Did a final pass on the Study Guide document to ensure all formatting was correct. Made sure all tables, images, and text aligned properly with the new design overhaul.
- **What resulted:** The Study Guide document was fully finalized and ready for submission.
- **What was learned:** None.
- **What happens next:** Fill out the Improvement Summary and send the files to the CEO.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-21.png)

<br>

- **When:** November 28, 2026
- **Who:** 梁启德 (Quality Lead)
- **What was done:** Received the finished Project Showcase video from Luna. Prepared to present the project showcase on December 4th.
- **What resulted:** The Project Showcase video was ready and the presentation was prepared.
- **What was learned:** None.
- **What happens next:** Present the Project Showcase on December 4th.
- **AI Use:** None.

<br>

- **When:** November 28, 2026
- **Who:** KHOJANOVA ALINA (Visual Design Lead)
- **What was done:** Created the PowerPoint presentation for the Project Showcase based on Solyn's outline. Designed the slides to be visually engaging and easy to follow for the audience.
- **What resulted:** The Project Showcase PPT was completed and ready for Luna to use for the video.
- **What was learned:** None.
- **What happens next:** Write the PPT Improvement Summary.
- **AI Use:** None.

![alt text](../assets/project-log-evidence/project-log-evidence-3-23.png)

<br>

- **When:** November 28, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Created the video for the Project Showcase based on Solyn's showcase outline and the finished PPT.
- **What resulted:** The Project Showcase video was completed.
- **What was learned:** None.
- **What happens next:** Fix the last video if any issues remain.
- **AI Use:** None.

<br>

- **When:** November 28, 2026
- **Who:** 谢美美 (Video Lead)
- **What was done:** Had to redo the last video tutorial because I used the wrong version of the renewed PPT in the previous recording. Rerecorded it with the correct final PPT.
- **What resulted:** The last video tutorial was corrected with the proper final PPT.
- **What was learned:** None.
- **What happens next:** Prepare for final exams.
- **AI Use:** None.

<br>

- **When:** November 28, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Uploaded the images sent by the CEO into the Markdown files. Added the glossaries into the Markdown documents.
- **What resulted:** All images and glossaries were properly placed in the content.
- **What was learned:** None.
- **What happens next:** Add the Test Bank questions and submit.
- **AI Use:** None.

<br>

- **When:** November 28, 2026
- **Who:** MARGARIT SERBAN ALEXANDRU (Content Lead)
- **What was done:** Added the Test Bank questions into the Markdown files. Finalized all remaining updates and submitted the Markdown assignment.
- **What resulted:** The Markdown assignment was fully finalized and submitted on time.
- **What was learned:** None.
- **What happens next:** Prepare for final exams.
- **AI Use:** None.

<br>

- **When:** November 28, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed the Markdown changes. Received the improvement summary from a teammate and significantly rewrote and restructured it. Submitted the Markdown assignment.
- **What resulted:** Markdown assignment submitted.
- **What was learned:** None.
- **What happens next:** Fix and submit the final PPT and Study Guide.

![alt text](../assets/project-log-evidence/project-log-evidence-3-12.png)

#### November 29, 2026

- **When:** November 29, 2026
- **Who:** AL-HATTAMI HAMID (Visual Design Lead)
- **What was done:** Filled out the Study Guide Improvement Summary for the final submission, detailing the design changes and revisions made based on feedback. Sent the final Study Guide files and the summary to the CEO.
- **What resulted:** The Study Guide and its Improvement Summary were completed and handed off to the CEO for submission.
- **What was learned:** None.
- **What happens next:** Prepare for final exams.
- **AI Use:** None.

<br>

- **When:** November 29, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed the final PPT, fixed the fonts for Chapters 5-8, and corrected misplaced text. Submitted the fixed final PPT. 
- **What resulted:** Final PPT is fixed and submitted.
- **What was learned:** None.
- **What happens next:** Review the final showcase video.

![alt text](../assets/project-log-evidence/project-log-evidence-3-13.png)

<br>

- **When:** November 29, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed the final Study Guide and its improvement summary, making small changes and adding proving screenshots. Wrote the improvement summary for the Test Bank and included images. Submitted the Stage 3 Study Guide and Test Bank.
- **What resulted:** Final Study Guide, and Test Bank were fixed and submitted.
- **What was learned:** None.
- **What happens next:** Review the final showcase video.

![alt text](../assets/project-log-evidence/project-log-evidence-3-14-1.png)

![alt text](../assets/project-log-evidence/project-log-evidence-3-14-2.png)

#### November 30, 2026

- **When:** November 30, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Reviewed Solyn's project showcase video and sent him points to revise. Noted that the separation between deliverables was unclear and the narration felt slowed down at moments.
- **What resulted:** Feedback sent for final revisions.
- **What was learned:** None.
- **What happens next:** Update the Learning Center one last time.

#### December 1, 2026

- **When:** December 1, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Updated the Learning Center thread with all main Stage 3 deliverables.
- **What resulted:** The thread was fully up-to-date.
- **What was learned:** None.
- **What happens next:** Finalize the remaining submissions.

#### December 2, 2026

- **When:** December 2, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Finalized and submitted the Stage 3 Video Tutorials assignment. Reviewed the newly submitted videos from Luna. Remade the entire improvement summary to accurately reflect changes based on feedback. Converted final files properly into `.mp4` format, verified file sizes, and submitted the package to Lexue.
- **What resulted:** The Stage 3 Video Tutorials and updated improvement summary were submitted.
- **What was learned:** None.
- **What happens next:** Finalize the Final Project Report.

<br>

- **When:** December 2, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Compiled and submitted the Final Project Report, Process Records, and Improvement Summary. Read the full assignment description and built the entire report template from scratch. Wrote missing sections, including how materials connect and a concrete step-by-step learning route. Properly formatted all project logs from all three stages, inserted all team improvement summaries, and ensured consistent headings, page numbers, and tables before submitting to Lexue.
- **What resulted:** The complete Final Project Report was submitted to Lexue as one PDF.
- **What was learned:** None.
- **What happens next:** Finalize the Personal Logs assignment.

![alt text](../assets/project-log-evidence/project-log-evidence-3-15.png)

<br>

- **When:** December 2, 2026
- **Who:** KHO EDUARD (CEO)
- **What was done:** Compiled and submitted the Personal Learning and Work Logs assignment. Explained the requirements of the final reflection to every team member. Gathered all personal logs, properly reformatted everything to match the required template, combined them into one document, added the cover page and contents list, and ensured each member's section started on a new page. Submitted to Lexue.
- **What resulted:** The combined Personal Logs and Final Reflections document was submitted to Lexue.
- **What was learned:** None.
- **What happens next:** Prepare for the final exam.