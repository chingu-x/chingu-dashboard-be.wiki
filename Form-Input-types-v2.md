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
These are radio inputs with icons. In the question configuration, each option includes both a text template like `{{greenRocket}}` and a corresponding parseConfig object that specifies the icon name and URL. For example, an option might be configured as:
```javascript
...
{
    text: "{{greenRocket}} We have had a good start!",
    parseConfig: {
        icon: "greenRocket",
        iconUrl: ".../greenRocket.png"
    }
}
```
When the input type is `radioIcon`, the frontend can use the parseConfig to replace any template pattern `{{iconName}}` with the corresponding icon image. This allows for consistent icon mapping and easy icon asset management.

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
This could be a “yes/no”, “true/false” etc question. Each boolean question uses parseConfig to define the labels and their corresponding values.

The question is formatted with choice labels in a template string, followed by the question text:

`{{yes,no}}Did you deploy to Production at the end of the sprint?`

The parseConfig for this would look like:
```javascript
...
parseConfig: {
yes: "Yes",
no: "No"
}
```

> [!IMPORTANT]
> Note that in the parseConfig object:
> - The `yes` property defines the display text for the true value
> - The `no` property defines the display text for the false value
> - The template labels (`{{yes,no}}`) must match the parseConfig property names
> 
> This format allows you to customize how boolean choices are displayed to users while maintaining consistent true/false mapping in the backend.

![input-8](https://github.com/user-attachments/assets/82c37536-40ea-4f6e-a426-7b16a335a426)

## scale
Scale text will be stored in the question in `{{1,10}}` brackets.
Scale questions use parseConfig and optionGroup to create a numeric rating system with labeled endpoints. The question format combines scale labels within template brackets:

`{{Not Likely,Extremely Likely}}On a scale of 0-10, how likely are you to suggest Chingu to a friend or colleague?`

The configuration includes:
```javascript
...
parseConfig: {
min: "Not Likely",
max: "Extremely Likely"
}
optionGroup: {
name: "chingu-scale",
optionChoices: [1,2,3,4,5,6,7,8,9,10]
}
```
> [!IMPORTANT]
> The parseConfig defines the scale's endpoint labels, while the optionGroup creates the numeric choices available to users. The frontend uses this configuration to render a scale from 1-10 where:
> - "Not Likely" labels the minimum end (1)
> - "Extremely Likely" labels the maximum end (10)

![input-9](https://github.com/user-attachments/assets/513de25b-9611-47b3-b145-44d963facfc6)
