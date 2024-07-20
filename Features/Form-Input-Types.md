## text
default (textArea)

![input-1](https://github.com/user-attachments/assets/2281a806-9ab0-4689-951a-c89791cffc0e)

## shortText
one line text

## url
![input-2](https://github.com/user-attachments/assets/1c30c20b-f2a3-455a-973c-acd145a545af)

## radio
![input-3](https://github.com/user-attachments/assets/74ab0eb0-dcf7-41d1-930a-0f157372f15b)

## radioIcon
These are radio with icons, icons will be marked like this `{{greenRocket}}`
so the first option would be `{{greenRocket}}` We have had a good start!
frontend can then replace anything with `{{ something }}` into icons when the input type is `radioIcon`

![input-4](https://github.com/user-attachments/assets/b8eb2071-5b2e-4ea4-be10-0ab7d7dbc630)

## radioGroup
“radio group” is a group of questions (subQuestions in the database), they all have the same choices, and the same question ( question is saved in the “parent” question)

![input-5](https://github.com/user-attachments/assets/b4860e07-e58c-4e0a-ba33-62d3a866b3cc)

## checkbox
users can select multiple options

![input-6](https://github.com/user-attachments/assets/eb71f488-9b29-4304-9512-4c5bcae94979)

## teamMembersCheckbox
checkboxes with team member, frontend to render the choices, and send selected as text back to the backend, e.g. `Jane, Jackson`

![input-7](https://github.com/user-attachments/assets/3fcfbd9f-d19e-4edb-856d-59b253187f83)

## number


## boolean
This could be a “yes/no”, “true/false” etc question

choice lables will be appended to the question like so for the below question,
`{{yes,no}}Did you deploy to Production at the end of the sprint?`

> [!IMPORTANT]
> Note that the first label indicates a true value, and the second label indicates a false value

![input-8](https://github.com/user-attachments/assets/82c37536-40ea-4f6e-a426-7b16a335a426)

## scale
Scale text will be stored in the question in `{{1,10}}` brackets.
So the question would be
`{{Not Likely,Extremely Likely}}On a scale of 0-10, how likely are you to suggest Chingu to a friend or colleague?`

![input-9](https://github.com/user-attachments/assets/513de25b-9611-47b3-b145-44d963facfc6)
