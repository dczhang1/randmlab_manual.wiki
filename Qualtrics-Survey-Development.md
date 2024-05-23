# Survey Creation

Survey Naming: Use descriptive survey names and consistent naming conventions. A good survey name should include title of the study, the date of survey administration, and additional delineators for the survey within a series of studies. 

**For example**
![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/85fe278a-f22f-49f5-ada5-64f36170f201)

I also advise using the Qualtrics folder system to organize your surveys. This is especially useful when there are multiple surveys to the same study, or related set of studies. 

# Survey Blocks

Qualtrics surveys can be organized into [blocks](https://www.qualtrics.com/support/survey-platform/survey-module/block-options/block-options-overview/), which is a easy way to organize different sections of the survey. 

The first block "Default Question Block" should be used for consent script, informed consent, or any personal ID (e.g., LSU Student ID, or Prolific ID)

**For example**
![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/ff21cd15-19a5-4a1b-b330-c7dc1482292e)

For survey research, I advise using a new block for every single psychological measure, and naming the block with an abbreviation of the measure. Within the block, you can use matrix tables to create multi-item scales. The reason is that it allows you to easily see what measures are included in your survey, and remove/relocate them easily and efficiently.

**For example**
![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/400b4acc-3554-4488-8843-4e13ac2b2dff)

# Question Types

Please use the appropriate question type based on the needs of the item/question. With that said, the following question types will be commonly used. 

**Matrix table** is most frequently used for multi-item psychometric measures using Likert scales:

![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/fece771c-3602-4a65-b474-805b4ef15364)

**Text entry** can be used for open-ended text responses. Some variables suitable for text entry include age, occupation, job title, etc. 

![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/a07621de-d14c-4bce-a76c-f5d571ea859f)

**Multiple choice** is the most flexible and is used for single Likert-style items with discrete choices. 

![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/c8a57fd0-6577-4035-b0bd-69307a6ca02c)

Multiple choice questions can also be formatted as "Drop-down" (see "Format" option under "Edit Question"). This is useful when there are many (e.g., 7 or more) discrete choices. 

![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/5bd6c30c-5519-4800-acc0-5d12e1289fd6)

When using multiple choice questions, it is best to have one on each new page, to improve readability. 

# Coding and Labels

I recommend manually checking the value coding and question export tags for all your survey items. Sometimes, the process of adding/removing items may shuffle the labels. This option is also useful when there is an attention check question embedded in a questionnaire. I advise labeling attention check question separately while keeping other questions in original item order. The Recode Values menu can be found by expanding the "Question Behavior" tab after selection the question. Of course, you can do this in the backend in R. But it is easier to prepare the survey up front to be more readable to reduce error later. 

![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/28913852-e858-48d9-90dc-350153e57260)

# Naming Conventions

Using consistent naming conventions makes your survey more reusable and readable. Below are some general naming conventions for surveys in this study. 

- Use all caps when labeling items, scales, or blocks. (e.g., NEUROTICISM)
- Never use spaces in labeling. Underscore is preferred (e.g., RISK_STYLE)
- Keep variable labels at a reasonable length (8 to 10 characters max). 

# Attention Check

Use attention check questions throughout a survey. Generally, use one attention check question if the survey is less than 5 minutes and two attention check questions for surveys between five and ten minutes. If the survey is administered on Prolific, you must follow their [policies](https://researcher-help.prolific.co/hc/en-gb/articles/360009223553-Prolific-s-Attention-and-Comprehension-Check-Policy). 

I also recommend using Qualtrics' internal [scoring](https://www.qualtrics.com/support/survey-platform/survey-module/survey-tools/scoring/) option to "score" your attention check questions. This process is easier manually scoring. 

# Other Options

**Response Requirements**: I suggest using "Request Response" for all survey items. "Force Response" should only be used under special circumstances. Generally, participants have the right to skip any questions so Force Response is rarely an appropriate option unless in experimental designs where a response is required. 

**Prolific Integration**: If the survey is administered on Prolific, make sure to follow the [integration guide](https://researcher-help.prolific.co/hc/en-gb/articles/360009224113-Qualtrics-integration-guide) which include how to use custom survey links, automatically linked Prolific IDs, and custom completion codes. 

**Validation**: Add validation is an option to ensure that open-ended responses adhere to certain formats (e.g., number only). The following might be used as an example to ensure open-ended entries of Age follow specific formats. 

![image](https://github.com/dczhang1/randmlab_manual/assets/33037949/0925d8b7-44e7-40b0-b1dc-f5d3949c38d5)


# Codebook

Please use this template to create a [codebook](https://lsumail2.sharepoint.com/:x:/r/sites/Team-HSS-PsychologyIOPsychologyArea-RANDMLab/Shared%20Documents/RANDM-Lab%20%F0%9F%A4%96/Resources/CodebookTemplate.xlsx?d=w085a5b9bb56d4c3884b41c3b1fe84c1d&csf=1&web=1&e=KNVQek) for your survey. I generally advise creating the codebook after the data is collected because there are often last minute changes to the survey that may not be captured in the codebook if it is created too early in the process. 

# Advanced Design and Features

[Qualtrics and SONA Integration](https://www.sona-systems.com/help/qualtrics/)



# Checklist

Below is a non-exhaustive checklist for your survey. 

## Survey Naming
- [ ] Use descriptive survey names.
- [ ] Include the title of the study, the date of survey administration, and additional delineators.
- [ ] Use the Qualtrics folder system to organize your surveys.

## Survey Blocks
- [ ] Use the "Default Question Block" for consent script, informed consent, or any personal ID.
- [ ] Create a new block for each psychological construct/scale.
- [ ] Name each block with an abbreviation of the measure (e.g., NEO-PI)
- [ ] Use matrix tables for multi-item scales within blocks.

## Question Types
- [ ] Use matrix table for multi-item psychometric measures using Likert scales.
- [ ] Use text entry for open-ended text responses (e.g., age, occupation, job title).
- [ ] Use multiple choice for single Likert-style items with discrete choices.
- [ ] Format multiple choice questions as "Drop-down" for many discrete (7 or more) choices.
- [ ] Place each multiple choice question on a new page for readability.

## Coding and Labels
- [ ] Manually check value coding and question export tags for all survey items.
- [ ] Label attention check questions separately.
- [ ] Use the "Recode Values" menu for adjusting value (e.g., reverse scoring).
- [ ] Use all caps when labeling items, scales, or blocks.
- [ ] Avoid spaces in labeling; use underscores instead.
- [ ] Keep variable labels at a reasonable length (8 to 10 characters max).

## Attention Check
- [ ] Include attention check questions throughout the survey.
- [ ] Use one attention check question for surveys less than 5 minutes.
- [ ] Use two attention check questions for surveys between five and ten minutes.
- [ ] Follow Prolific's attention and comprehension check policy if applicable.
- [ ] Use Qualtrics' internal scoring option for attention check questions.

## Other Options
- [ ] Use "Request Response" for all survey items.
- [ ] Use "Force Response" only under special circumstances.
- [ ] Follow the Prolific integration guide if administering the survey on Prolific.
- [ ] Add validation for open-ended responses (e.g., number only for age).

## Codebook
- [ ] Use the provided codebook template.
- [ ] Create the codebook after data collection to capture any last-minute changes to the survey.

## Quality Check
- [ ] Ask multiple people to test the survey for length
- [ ] Generate fake data to review data structure and completeness
- [ ] Review output variable labels
- [ ] Make sure unique identifers (e.g., Prolific ID, Student ID) are included in all multi-wave surveys.
