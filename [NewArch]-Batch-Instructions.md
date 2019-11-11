# How to run a test batch?
1. Add a batch with necessary configuration
2. Open a new tab in incognito mode
3. Press 'Test Batch' button
4. If batch did not start, open some more tabs and join the batch from them.
5. Check already opened tabs, maybe batch is already running in them

# Current template features
## Single/Multi Team switch
### Single Team Batches
* Need n users to start (where n = teamSize)
* Need at least 1 midsurvey with select question
* Need at least 4 rounds
* There is a best/worst round reconvene system.
* There is a system of randomization of last 2 rounds

### Multi Team Batches
Need n users to start

Just regular old batches

## Pinned content
Messages that will be pinned at the top of the chat during round.

Text - text that will be displayed on the top of the chat

HTML content(optional) - content that will be displayed after clicking on the Text

There may be several messages on the round

## In-round poll 
* Foreperson - a poll for choosing the foreperson of the team. After a person gets more than (teamSize * poll.threshold) votes he/she becomes foreperson of the round.
* Casual - a poll with preset options. Just like a survey, but with the ability to re-vote.

## Reading periods
Periods in which users have time to read some content. Appear after pre-survey, before chat period.

## Post survey
Survey that appears after the last round, before the manipulation check.

## Pre survey (at the top of the addTemplate page)
Survey that appears before the first round, at the very start of the batch

## Selective-masking 
In development

# Current Batch features

## Gender avatar
If prepresurvey (the one before the batch) has a question:

"What is your gender?"

1. Male

2. Female

3. Prefer not to say

After answering it, user avatar will be gender-based

## Best round functions
Calculated by the results of the midsurveys (only select questions). 

For example:

Question1:

Option1

Option2 (selected)

Option3

Question2:

Option1

Option2

Option3 (selected)

Score = 2 + 3 = 5

1. Highest score.
A round with maximum (score1 + score2 + ... + scoreN) / N is returned where N is the number of people in the team
2. Lowest score.
A round with minimal (score1 + score2 + ... + scoreN) / N is returned
3. Closest to average.
A round with the score closest to average expected score is returned. 
Average expected score equals the score which we would receive, if in every received survey the middle option was selected
4. Random.
Returns random round from 1 to n - 1, where n = number of rounds

## Reconvene worst
Only matters for ST(single-team) batches.
If selected, besides the best round, which gets reconvened in every ST batch, the worst round is being reconvened. Worst round is being calculated by a function, which is opposite to best round function. Worst round is usually (n - 1)th round

## Randomize last 2 rounds
Only matters for ST batches
If selected, the last and the one-before-last rounds are 50/50 to switch. If the switch(reconvene worst) is off, that just means, that the reconvene of the best can happen on nth or (n - 1)th round. 
If the switch is on, best and worst round are 50/50 to happen on the nth and (n - 1)th round. The tasks will be as established on the template, if the rounds switch (best round happens on (n - 1)th, the task on (n - 1)th round will be the (n - 1)th task, not nth).

## Select template
The available templates are filtered. If the single-team option is chosen, there will be no multi-team templates and other way around

## Masked
Users of the chat will be masked/unmasked

## With avatars
Users will see avatars or not

## With team roster
On the manipulation check there will/will not be the team rosters

## With auto-stop 
The will/will not be a batch stop after n minutes of waiting for the necessary amount of users, where n = 35 