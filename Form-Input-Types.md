## text
default (textArea)

Open image-20240504-144131.png
image-20240504-144131.png

## shortText
one line text

## url
Open image-20240504-144104.png
image-20240504-144104.png

## radio
Open image-20240504-143111.png
image-20240504-143111.png

## radioIcon
These are radio with icons, icons will be marked like this `{{greenRocket}}`
so the first option would be `{{greenRocket}}` We have had a good start!
frontend can then replace anything with `{{ something }}` into icons when the input type is `radioIcon`

Open image-20240504-144442.png
image-20240504-144442.png

## radioGroup
“radio group” is a group of questions (subQuestions in the database), they all have the same choices, and the same question ( question is saved in the “parent” question)

Open image-20240504-143128.png
image-20240504-143128.png

## checkbox
users can select multiple options

Open image-20240504-150437.png
image-20240504-150437.png

## teamMembersCheckbox
checkboxes with team member, frontend to render the choices, and send selected as text back to the backend, e.g. `Jane, Jackson`

Open image-20240504-150828.png
image-20240504-150828.png

## number


## boolean
This could be a “yes/no”, “true/false” etc question

choice lables will be appended to the question like so for the below question,
`{{yes,no}}Did you deploy to Production at the end of the sprint?`

> [!IMPORTANT]
> Note that the first label indicates a true value, and the second label indicates a false value

Open image-20240505-090218.png
image-20240505-090218.png

## scale
Scale text will be stored in the question in `{{1,10}}` brackets.
So the question would be
`{{Not Likely,Extremely Likely}}On a scale of 0-10, how likely are you to suggest Chingu to a friend or colleague?`

Open image-20240504-151036.png
image-20240504-151036.png


Add label